---
adr: 0026
title: 'Hybrid lighting: Matter-over-Thread fixtures driven by Home Assistant, CAN for the rest; radios-off narrowed to bridges'
status: 'Accepted'
date: '2026-12-14'
acceptedDate: '2026-12-14'
deciders: ['Alberto']
author: 'Claude'
dependsOn:
  - 'ADR-0003: Centralized single-controller with on-board fallback (HA drives when up, board drives when down; Zigbee/Thread fixtures HA-only)'
  - 'ADR-0012: Hold/release button gestures, continuous control in HA'
  - 'ADR-0013: Gateway-local relays, single-click fallback (bindings.yaml = what the house does when HA is down)'
  - 'ADR-0020: CAN actuator nodes (the `output` target kind)'
amends:
  - 'ADR-0025 §6: "radios off" stays mandatory on bridges; on the nodo 503 (ESP32-C6) button node it becomes a per-profile choice, and a Thread/Matter profile is admitted only after the bench gate below passes.'
  - 'ADR-0008 Context §1: a node built on a Thread/Matter profile is reachable over Thread and is updated over it, not only physically. The rejected alternative "WiFi-OTA on nodes just for updates" stays rejected.'
relatedDocuments:
  - docs/adr/0005-can-bus-topology-segmented-multi-bus.md
  - docs/adr/0010-security-posture-accepted-risk-record.md
  - docs/adr/0017-node-profiles-and-canbed-bridge.md
  - registry/bindings.yaml
  - boards/esp32-c6-nodo503.yaml
  - lighting/CLAUDE.md
---

# ADR-0026: Hybrid lighting — Matter-over-Thread fixtures driven by Home Assistant, CAN for the rest

## Status

**Accepted** (2026-12-14). Two decisions:

1. **Now:** fixtures that support Matter over Thread are controlled by Home Assistant through its
   Matter integration (topology A below). Everything else stays on the existing CAN/relay path.
2. **Narrowing of "radios off":** the rule stays mandatory for bridges. On the ESP32-C6 button node
   it becomes a per-profile choice, so that a later Thread/Matter button profile (topology C) is
   possible. Such a profile is **not admitted yet**: it waits for the bench gate in
   [Decision §3](#3-the-bench-gate-for-a-threadmatter-button-profile).

Nothing in firmware changes with this ADR.

## Context

The lighting system so far assumed two kinds of fixtures: wired circuits switched by the lighting
controller's relay bank or by CAN actuator nodes (ADR-0013, ADR-0020), and radio fixtures (Zigbee
at the time) that only Home Assistant can drive (ADR-0003 point 4, `ha_only`). Many of the fixtures
now planned support **Matter over Thread**, which makes a third option possible: control that does
not go through Home Assistant at all, because Matter defines device-to-device control (a switch's
OnOff/LevelControl client bound to a light's server through the Binding cluster).

The direct-control benefit depends entirely on **where the command travels**, not on the fixture
speaking Matter. Three topologies were considered.

| | Path | HA down | New dependencies |
|---|---|---|---|
| **A** | button → CAN → lighting controller → HA event → HA Matter integration → light | Matter lights do not respond (as Zigbee did) | Thread border router; HA's Matter server (mainstream) |
| **B** | button → CAN → lighting controller acting as Matter controller → light | Lights respond | 802.15.4 radio co-processor on the T-Connect Pro (ESP32-S3 has none) **and** a Matter controller/commissioner role inside ESPHome |
| **C** | button node is itself a Matter device, bound to the light | Lights respond | `esphome-matter` external component and OpenThread on every such node |

### Topology B is not available

The `esphome-matter` external components implement the Matter **device** side. No ESPHome-side
Matter controller or commissioner was found (December 2026). B would also put a new radio and a
new protocol stack on the controller that is the system's single point of failure (ADR-0003).

### The "radios off" rule, re-examined

Topology C needs the 802.15.4 radio on the nodo 503 (ESP32-C6-WROOM-1, antenna already kept clear
on the PCB). Today every node and bridge runs with radios off. Tracing the rule to its sources:

| Source | Reason given | Applies to |
|---|---|---|
| ADR-0005 | The WiFi stack is a common source of heap/stack instability; a bridge must live on CAN only | **Bridges.** A crashed bridge drops a whole segment. |
| ADR-0008 | Cites "NFR-5" (node isolation: no WiFi, no OTA, no API) and rejects WiFi-OTA on nodes | Nodes. NFR-5 came from the archived canbus PRD and is not in this repo any more. |
| ADR-0010 | Nodes are receive-inert, so no persistent compromise is possible; no keys on ~100 nodes; RP2040 has no secure boot | RP2040 nodes |
| ADR-0017 | Radios off is structural on the RP2040: it has no radio | CANBed nodes |
| ADR-0025 §6 | "As on every other node"; enabling it on wall nodes "would be a separate decision" | C6 nodes |

For bridges the rule has a concrete reason and a concrete cost of failure. For C6 button nodes it
was inherited: when it was set, a radio on a button node brought cost and no benefit. Each argument,
applied to a C6 button node running Thread + Matter:

- **Stack instability.** Thread is not WiFi (no WiFi driver, DHCP or roaming), but the Matter stack
  is large. The real cost is that **CAN and Matter share one crash domain**: a panic in the Matter
  stack reboots the node, and its CAN buttons are dead for the few seconds of the reboot. The node
  comes back silent, so ADR-0005's "never babble" still holds, and the damage stays in one room,
  never a segment.
- **Frozen firmware (ADR-0008).** Here the radio helps: a Thread node can be updated without opening
  the wall, the problem ADR-0008 accepted leaving unsolved. The price is that those nodes become a
  fleet to maintain (updates, compatibility with HA's Matter server, the pinned `esphome-matter`
  revision).
- **Security (ADR-0010).** The node stops being receive-inert: it accepts commands by radio, within
  Thread range, including from outside the house. Matter brings its own authentication (fabric
  certificates, ACLs), and the C6, unlike the RP2040, has secure boot and flash encryption. A new
  accepted risk, not a blocker.
- **Double action.** If a button both fires its CAN event and drives a light over Matter, HA must
  not also act on that light. This is the pattern ADR-0003 already uses for authoritative local
  bindings: the node acts, HA observes. It needs the binding manifest to say so.

## Decision

### 1. Matter-over-Thread fixtures are driven by Home Assistant (topology A)

- A Matter-over-Thread fixture is commissioned into Home Assistant's Matter integration and is driven
  by HA on the button's CAN event, like any `ha_only` fixture in ADR-0003.
- **No change to `registry/bindings.yaml`.** That file records what the house does when HA is down
  (ADR-0013), and under topology A a Matter fixture does nothing when HA is down. It has no binding,
  exactly like a Zigbee fixture.
- The HA automations that map a button to a Matter fixture belong to lighting (AD-5:
  `lighting/home-assistant/`). Hold/release dimming keeps working as in ADR-0012, with HA sending
  the Level Control commands.
- Wired circuits keep the CAN/relay path, the `ha_ready`/ACK arbitration and the single-click
  fallback unchanged.
- A **Thread border router** is required. It is a dedicated, **Ethernet-attached** device, in line
  with the controllers (all on Ethernet) and with Home Assistant running as a VM, where a USB
  dongle would need passthrough and would sit wherever the server is. The choice is an
  **SMLIGHT SLZB-xU** (PoE), running OpenThread Border Router **on the device itself**, so the
  border router does not live inside the Home Assistant VM and keeps running when HA is down
  (which also serves bench criterion 3 below). Home Assistant reaches it through its REST API.
  Not chosen: the ESPHome OpenThread border-router mode on an ESP32-C6 (experimental, one 2.4 GHz
  path shared with WiFi); a network-attached radio (RCP) driven by HA's OTBR add-on (the border
  router would live in the HA VM, and the radio link to it crosses the LAN); the Home Assistant
  Connect ZBT-2 (USB). The on-device mode still has to prove itself: see open item 1.

### 2. "Radios off" is narrowed

- **Bridges:** radios off stays mandatory, for the reason ADR-0005 gives. Never add `wifi:`, `api:`,
  `ota:`, `bluetooth:` or `openthread:` to a bridge entry point.
- **RP2040 nodes:** unchanged; they have no radio.
- **ESP32-C6 button nodes:** the existing `buttons-c6` profile stays radio-off. A radio may be enabled
  only through a **dedicated profile** (working name `buttons-c6-matter`) whose purpose is a named
  benefit: here, direct Matter control of fixtures. A room gets that profile only where it has
  Matter fixtures to bind.
- What replaces the untraceable NFR-5: *nodes are wired-only by default; a radio is enabled only by
  a profile whose ADR names the benefit; bridges never.*

### 3. The bench gate for a Thread/Matter button profile

The `buttons-c6-matter` profile is admitted by a follow-up ADR after a bench test on a nodo 503
passes all of the following:

1. **Coexistence.** CAN buttons + OpenThread + `esphome-matter` run for at least 14 days with
   button traffic on the bus: no unexpected reboot, stable minimum free heap, no CAN event lost
   during Thread or Matter activity.
2. **Direct control with HA down.** A binding from a node button to a Matter light switches the light
   with Home Assistant stopped.
3. **Direct control with the border router down.** Same test with the border router off. Matter
   over Thread resolves peers through the border router's SRP/DNS-SD service, so a binding may
   survive HA down but not border-router down. The result is recorded either way: if it fails,
   "direct" means "independent of HA, dependent on the border router", and the follow-up ADR
   states that.
4. **Dimming.** Hold/release (ADR-0012) maps to Level Control Move/Stop sent by the node and stops
   reliably on release.
5. **Crash behaviour.** A forced panic in the Matter stack reboots the node; the CAN side comes back
   without holding the bus or emitting garbage.
6. **Update path.** The node is updated over Thread (ESPHome OTA over the Thread IPv6 link, or Matter
   OTA), with an OTA password (ADR-0010).

### 4. What a Matter binding will mean (deferred to the follow-up ADR)

Under topology C a Matter binding acts **always**, not only when HA is down. It is therefore a
different kind of entry from today's fallback bindings. When C is admitted, lighting defines its
schema (a `matter` target kind or a separate section), and HA must treat that button/light pair as
"node acts, HA observes". Because the manifest hash covers `bindings.yaml`, the change is an AD-6/AD-7
contract change made by lighting with canbus regenerating both sides in one commit. Commissioning
data for Matter nodes (fabric membership, setup codes) needs a home that is not plaintext git.

## Consequences

### Positive

- Every Matter-over-Thread fixture is usable now, with no firmware change and no new dependency in
  ESPHome.
- The fixture choice is no longer limited by what the CAN/relay path can drive.
- The radio-off rule now says why it exists where it is kept, so later decisions can weigh it
  instead of inheriting it.
- Topology C stays open, and its cost is to be measured on the bench rather than assumed.

### Negative / costs

- Under topology A, Matter fixtures do not respond when HA is down. Wired circuits keep their
  single-click fallback; Matter fixtures have none. This is the same degradation the Zigbee plan had.
- A Thread border router becomes part of the lighting system's live path.
- If topology C is adopted later: the `esphome-matter` dependency (early development, community
  maintained, several forks) lands on nodes in walls; those nodes become an updatable fleet to keep
  current; a radio attack surface is added to the ADR-0010 record.

## Alternatives considered

- **Topology B (the lighting controller as Matter controller).** Rejected: no ESPHome Matter
  controller role exists, the T-Connect Pro needs an extra radio co-processor, and the extra stack
  lands on the system's single point of failure.
- **Topology C now.** Rejected for now: `esphome-matter` is early-stage, HA's binding support is
  partial (community scripts, beta UI, reported defects between some switch/bulb pairs), and the
  shared-crash-domain cost is unmeasured. Kept open through the bench gate.
- **Keep radios off on every node.** Rejected: on C6 button nodes the rule had no stated benefit, and
  it would close topology C without measuring it.
- **Lift radios off everywhere.** Rejected: on bridges the reason holds and the cost of a crash is a
  whole segment.

## Open items

1. **Border router bring-up (SMLIGHT SLZB-xU, on-device OTBR).** As of December 2026 SMLIGHT's
   changelog marks the on-device mode experimental in stable SLZB-OS (since 3.2.7) and beta in dev
   builds, with recent dev fixes for deadlocks, a startup hang and IPv6 forwarding. Verify before
   relying on it: (a) the device limit, raised to 32 "Thread devices" with only 16 tested, and the
   changelog does not say whether it counts direct children or the whole network, which matters
   with one router per Matter light; (b) stability over weeks with HA discovering the border router
   over mDNS; (c) the REST API restricted to the HA host (the device supports an IP allowlist).
   Fallback if it fails: the Home Assistant Connect ZBT-2 on USB passthrough with HA's OTBR add-on,
   which topology A tolerates because under A HA down already means Matter lights down.
2. **Inventory**: which fixtures are Matter over Thread and which stay on relays or CAN actuators.
   This feeds the pending lighting circuit inventory (ADR-0013 open item 4).
3. **Bench gate** (§3), followed by the ADR that admits or rejects `buttons-c6-matter`.
4. **ADR-0010 addendum** for the radio surface, if topology C is adopted.

## Notes

`esphome-matter` status as of December 2026: the most active fork (DavidvtWout/esphome-matter)
requires ESP-IDF and ESPHome 2026.6.0+ with the `openthread` component, lists the ESP32-C6 as tested,
and describes itself as early development; forks claim button-to-light binding over Thread. None of
this has been tested in this repo.
