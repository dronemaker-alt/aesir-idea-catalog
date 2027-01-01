# Idea Index

| ID | Idea | Technology | Applies to | Status |
|---|---|---|---|---|
| IDEA-001 | OpenArm open-source robot architecture | manipulation, ROS, actuators | Cali-Spider, UGV, ROV | INVESTIGATE |
| IDEA-002 | Enclosed XY gantry inspection architecture | motion-control, machine-vision | Cali-Eye | INVESTIGATE |
| IDEA-003 | ESP32 battery telemetry dashboard | power, telemetry, web-UI | UAV, USV, UGV, bench | INVESTIGATE |
| IDEA-004 | Mobile carrier / mothership architecture | deployment, autonomy | integrated SAR, UGV | RAW |
| IDEA-005 | Precious Plastic recycling cell | recycling, fabrication | e-waste, outreach, lab | INVESTIGATE |
| IDEA-006 | Low-cost plastic shredder prototype | recycling, fabrication | outreach, proof-of-concept | RAW |
| IDEA-007 | Articulated Horus / animatronic head | mechanisms, HMI | lab interface, Cali terminal | RAW |
| IDEA-008 | Modular drone electronics-stack construction | structures, serviceability | ÆSIR UAV family | RAW |
| IDEA-009 | Legacy radio battery modernization | power, reverse-engineering | lab, field equipment | RAW |
| IDEA-010 | Fiber-linked carrier-to-deployed-vehicle architecture | comms, deployment | UGV/USV integrated systems | INVESTIGATE |
| IDEA-011 | Sonar logging / mapping workflow | sensing, mapping | USV/ROV, ISAR | INVESTIGATE |
| IDEA-012 | CAN telemetry/display architecture | CAN, diagnostics | UAV, UGV, USV, service tools | INVESTIGATE |
| IDEA-013 | OASIS/UROS HUMS-like monitoring concept | health-monitoring, diagnostics | fleet-wide ÆSIR systems | INVESTIGATE |
| IDEA-014 | BeagleBone-class embedded controller | embedded Linux, I/O | robotics, test equipment | RAW |
| IDEA-015 | Encoder feedback for mechanisms | sensing, motion-control | Cali-Eye rotary stage, robotics | INCORPORATED |
| IDEA-016 | Modular U-channel spine + printed stations | structures, fabrication | ÆSIR airframes | INCORPORATED |
| IDEA-017 | Sonobot 5 commercial USV benchmark | hydrography, sonar, modular USV | FISK, ISAR, integrated fleet | INVESTIGATE |
| IDEA-018 | Project Quiver open-source heavy-lift UAV reference | heavy-lift UAV, modular payloads, open hardware | Sleipnir, Jotun, ÆSIR UAV family | INVESTIGATE |
| IDEA-019 | ARC-TOP recoverable water-column profiler | CTD, recoverable profiler, UAV/USV payload | Randy USV, Sleipnir, Sonarlogger | INVESTIGATE |
| IDEA-020 | Handheld UAV commissioning & diagnostic terminal / transmitter backpack | RC, diagnostics, MAVLink, ELRS, retrofit HMI | field diagnostics, NOMAD, experimental transmitters | INVESTIGATE |\n| IDEA-021 | DJI air-link characterization / ÆSIR COMSEC bench | RF characterization, protocol analysis, telemetry security | DJI test articles, transmitter backpack, VTX/FPV service tool, NOMAD | INVESTIGATE |
| IDEA-022 | SwellPro SD4 amphibious/environmental UAV architecture reference | waterproofing, flotation, sealed avionics, modular propulsion, recovery | Jotun, Sleipnir, NOMAD, Randy USV | INVESTIGATE |
| IDEA-023 | Amphibious tracked robot / track-as-propulsor reference | amphibious UGV, tracked mobility, water propulsion, shoreline transition | UGV family, Bayou, Randy USV, NOMAD | INVESTIGATE |
| IDEA-024 | Portable Cali Core / docked embodiment architecture | local AI, offline inference, portable compute, capability manifests | NOMAD, Cali-Eye, Grimhild, UAV ground station | CONCEPT |
| IDEA-025 | Vicharak AXON RK3588 edge-compute reference | edge AI, machine vision, embedded Linux, heterogeneous compute | Cali-Eye, NOMAD, UAV ground station, Portable Cali docks | INVESTIGATE |

| IDEA-026 | [Cali-Bot V1 / Cali-Quad Echo voice interface](IDEA-026-cali-bot-v1-voice-interface.md) | voice HMI, offline speech, robotic embodiment | Cali-Bot V1, Portable Cali Core, NOMAD | INVESTIGATE |

| IDEA-027 | [Repurposed laptop motherboard compute modules](IDEA-027-repurposed-laptop-compute-modules.md) | e-waste, x86 compute, modular mounting, embedded Linux | lab, edge compute, mobile compute | RAW |

| IDEA-028 | [Articulated drone ground-test stand](IDEA-028-articulated-drone-test-stand.md) | test equipment, articulated fixtures, additive manufacturing, instrumentation | UAV family, flight-controller development, lab | RAW |

Individual cards can be added as investigation progresses. This index is deliberately cross-project: the same technology may solve problems in several systems.

## Provenance / Decision Log

### 2026-09-23

Project Quiver was authored late on 2026-09-22 CDT and committed on 2026-09-23 UTC. The ARC-TOP and IDEA-020 entries were authored and committed on 2026-09-23 CDT. Each entry below records a reference for investigation; none of these commits, by itself, changes a frozen ÆSIR hardware baseline.

| Idea / decision | Repository evidence | Source evidence | Affected ÆSIR projects | Current status | Next verification step |
|---|---|---|---|---|---|
| [IDEA-018 — Project Quiver](IDEA-018-project-quiver.md): retain as external prior art for modular heavy-lift architecture, payload interfaces, and release/documentation practice; do not replace the frozen U-channel-spine baseline without comparison evidence. | [Add reference card](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/8aea6865e9601cf3c3daa065c47474d49258e2a3); [index entry](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/2233f362f202721f84570dd494dd902fb529ea36) | [Project Quiver repository](https://github.com/Arrow-air/project-quiver); [discovery reel](https://www.instagram.com/reel/DdmmXmGyMnO/) | Sleipnir; Jotun; ÆSIR UAV family; NOMAD | **INVESTIGATE** — reference captured; no ÆSIR baseline change. | Freeze the upstream revision examined, then verify flight-tested maturity, licenses, payload mechanical/electrical interfaces, power protection, and data buses against the ÆSIR spine baseline. |
| [IDEA-019 — ARC-TOP](idea-019-arc-top-recoverable-profiler.md): mine the reusable deploy–profile–surface–recover architecture as a modular water-column payload, not a straight clone. | [Add reference card](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/0b6ca3d80ea010e8b1e8b2f40d4cdd5316a08934); [index entry](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/bd5e5793f039398b28a728bcd18ed8e910dc9ce3) | [Discovery reel](https://www.instagram.com/reel/Ddn9MJDiBFs/); [HardwareX paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9118920/); [published design/BOM dataset](https://data.mendeley.com/datasets/zdvb5hzv2x) | Randy USV; Sleipnir payloads; Sonarlogger; ÆSIR waterborne systems | **INVESTIGATE** — open reference and mission pattern captured; adaptation unverified. | Preserve a versioned copy of the design package and inspect its BOM, CAD, electronics, state machine, release mechanism, pressure housing, and recovery geometry; compare the later Aarhus winch-profiler work before selecting a carrier interface. |
| [IDEA-020 — Transmitter diagnostic backpack](IDEA-020-handheld-uav-commissioning-diagnostic-terminal.md): prototype a reversible external service module before considering a new integrated transmitter; prove one complete diagnostic path before expanding protocol coverage. | [Add reference card](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/947fd0f89a1e6e6ac97661c8fee50a209d63697b); [index entry](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/011d59b10e5065f1c423d795b5a408a2681f6f3e) | [Discovery reel](https://www.instagram.com/reel/Ddj8XmjCU-k/); user screenshot and design conversation, 2026-09-23 | ÆSIR field diagnostics; NOMAD; VTX/FPV service tool; experimental transmitters, including DJI candidates | **INVESTIGATE** — architecture direction selected; host interfaces and controllable functions not yet characterized. | Inventory each available transmitter's external module-bay, trainer, USB, UART, telemetry, and documented accessory/API paths; select one non-invasive host and demonstrate detect → diagnose → verify → record end to end. |


### 2026-09-24

| Idea / decision | Repository evidence | Source evidence | Affected ÆSIR projects | Current status | Next verification step |
|---|---|---|---|---|---|
| [IDEA-022 — SwellPro SD4 amphibious/environmental UAV architecture reference](IDEA-022-swellpro-sd4-amphibious-uav-reference.md): capture the architecture rather than clone the aircraft—sealed central equipment/flotation body with exposed, serviceable propulsion modules and recovery-oriented environmental design. | This commit adds the reference card, index entry, and dated provenance record. | [Eagle Eye Innovations discovery reel](https://www.instagram.com/reel/Ddq8ch5j0I0/); user screenshots and design conversation, 2026-09-24 | Jotun; Sleipnir; NOMAD field operations; Randy USV; sealed avionics/recovery modules | **INVESTIGATE** — architectural reference captured; no frozen ÆSIR airframe baseline change. | Verify SD4 construction, sealing strategy, flotation/recovery behavior, connector/payload interfaces, and serviceability; extract requirements for an ÆSIR sealed central pod and compare mass/CG/thermal penalties against the existing modular-spine baseline. |


### 2026-09-26

| Idea / decision | Repository evidence | Source evidence | Affected ÆSIR projects | Current status | Next verification step |
|---|---|---|---|---|---|
| [IDEA-023 — Amphibious tracked robot / track-as-propulsor reference](IDEA-023-amphibious-tracked-robot.md): investigate the visible deep-grouser track architecture as a possible dual-use terrestrial/water propulsor, with shoreline transition as the primary performance question. This is a reference, not a change to the Bayou or Randy USV baselines. | [Add reference card](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/064fd593f74f01c9bb166565daea4a47dad1c732); [index/provenance entry](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/f101de4d1d1742f6da197ed48d5ba4f9d7c993a5). | [Discovery reel](https://www.instagram.com/reel/DdwIrhOvvgV/); user screenshot and design conversation, 2026-09-26 | ÆSIR UGV family; Bayou conversion; Randy USV support systems; NOMAD; inspection payloads | **INVESTIGATE** — deep, paddle-like grousers are visible; track-only propulsion, performance, and repeatable exit remain hypotheses. Bayou and Randy USV baselines are unchanged. | Run the card's controlled A/B screen on one two-track rig: conventional versus deep-grouser tracks, five water runs and ten fixed wet-ramp exits per configuration; record speed, energy, heading, exit rate/time, peak current, and failure modes against the stated gates. |

| FCC logic-bearing component provenance requirement: treat programmable/data-bearing components as controlled provenance items; record manufacturer, production origin, part number, firmware/update path, communications capability, and applicable Covered List/NDAA evidence. This is a regulatory design driver, not a claim that existing authorized DJI aircraft are retroactively prohibited. | This commit adds the regulatory provenance decision to the dated log. | [Discovery reel](https://www.instagram.com/reel/DdwFaF5jd4a/), user screenshot and design conversation, 2026-09-26; FCC Third Report and Order / Covered List rulemaking to be archived as primary-source evidence. | RP2350/H743 flight controllers; ELRS and other RF modules; GNSS; Remote ID; companion computers; cameras/vision processors; telemetry; NOMAD; all future ÆSIR avionics BOMs | **ADOPTED — PROCESS REQUIREMENT** — provenance scrutiny applies to logic-bearing hardware; regulatory applicability for each part must be verified against current primary-source rules. | Archive the controlling FCC order and effective-date evidence; create a reusable logic-bearing-component provenance field set/checklist and apply it first to the RP2350 FC BOM and communications/navigation modules. |


### 2026-09-27

| Idea / decision | Repository evidence | Source evidence | Affected ÆSIR projects | Current status | Next verification step |
|---|---|---|---|---|---|
| [Logic-bearing component provenance checklist](logic-bearing-component-provenance-checklist.md): convert the adopted FCC-driven process requirement into a reusable component record and apply it provisionally to the RP2350 and H743 flight-controller BOMs. Keep silicon-family facts separate from unverified board implementation, sourcing, firmware, origin, and regulatory evidence. | [Source requirement](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/8c579d263766ef9a41ff72d5b71e976351ec66ad); [checklist and first BOM screens](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/c20fab8698a1c01bddb24aa45719cc36a47f00e2). | FCC Covered List, FCC UAS/UAS Critical Components FAQ and DA 25-1086; Raspberry Pi RP2350 datasheet/hardware-design guide; ST STM32H743 product documentation and AN2606, linked in the checklist. No exact RP2350 schematic/BOM or H743 board identity/BOM was present in this repository on 2026-09-27. | RP2350 reference flight controller; H743 flight controller; ELRS/telemetry; GNSS; Remote ID; all future ÆSIR avionics BOMs | **ADOPTED — PROCESS IMPLEMENTED; COMPONENT EVIDENCE OPEN** — reusable fields and initial screens exist. Verified family-level capabilities are labeled **PARTIAL**; unevidenced board/module selections remain **MISSING EVIDENCE**. No hardware baseline or compliance determination is changed. | Freeze the RP2350 schematic/BOM revision and photograph/transcribe the H743 board identifier and all logic-bearing markings. Reconcile those two evidence sets into exact MPN-level rows before any part is marked **VERIFIED**. |

| [IDEA-024 — Portable Cali Core](IDEA-024-portable-cali-core.md): preserve one local offline Cali identity and memory system in a rugged portable compute core while home/shop, Grimhild, and the UAV ground station provide interchangeable sensor/tool embodiments through explicit capability manifests. | [Origin and architecture card](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/db0bdd5e45e52e1bab0d9146b7ed69ee0cf9fdd7); this index/provenance update. | Design conversation with Phil and Patrice while watching *Free Guy*, 2026-09-27; Lauren's recurring crowd-scene appearance provides personal origin context. Film and family connection are inspiration, not technical evidence. | NOMAD; Cali-Eye; Grimhild; UAV ground station; ÆSIR lab and field systems | **CONCEPT** — origin and architecture recorded; no compute, dock, authority, or vehicle baseline selected. | Prove one portable identity/memory package across two simulated docks and a second host; require capability discovery, permission enforcement, refusal of unavailable tools, and complete action logging before selecting case or GPU hardware. |


| [IDEA-025 — Vicharak AXON RK3588 edge-compute reference](IDEA-025-vicharak-axon-rk3588-edge-compute-reference.md): retain the compact, interface-dense board as a Cali-Eye/NOMAD/ground-station reference and possible secondary Portable Cali host; do not promote it into an approved architecture from headline specifications. | [Reference card with provenance](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/f195a7f28df281fb35bc712cc5239670bce53ee0); this index/provenance update. | [Discovery reel](https://www.instagram.com/reel/DdvsTyEBSKp/); user screenshots and design conversation, 2026-09-27 CDT; [Vicharak AXON documentation](https://docs.vicharak.in/vicharak_sbcs/axon/axon-home/). | Cali-Eye; NOMAD; UAV ground station; Portable Cali docks; ÆSIR lab vision systems | **INVESTIGATE** — Vicharak/India board design and Rockchip/China RK3588 are recorded; the supporting component chain, firmware/update trust, exact configuration, power, performance and compliance evidence remain open. No ÆSIR compute or US-sourced baseline is changed. | Freeze the current Vicharak pinout/BSP documentation and create an MPN-level provenance table for the RK3588, wireless module, storage, Ethernet PHY, boot/update chain and NPU runtime; only then consider one camera → inference → logged-result Cali-Eye bench test. |


### 2026-10-13

| Idea / decision | Source evidence | Status / next verification |
|---|---|---|
| [IDEA-026 — Cali-Bot V1 voice integration](IDEA-026-cali-bot-v1-voice-interface.md): investigate repurposing the existing spherical Echo on the previously acquired quadruped as a local Cali voice terminal, without splitting Cali-Quad into a new project. | Owner-supplied photos and design-intent discussion, 2026-10-13 CDT; [EchoMuse discovery reel](https://www.instagram.com/reel/DeU_t32DJOx/). Image binaries remain in the conversation, not in Git. | **INVESTIGATE** — identify sphere generation and quadruped controller; verify supported firmware and local speech path before motion integration. |


### 2027-01-01

| Idea / decision | Source evidence | Status / next verification |
|---|---|---|
| [IDEA-028 — Articulated drone ground-test stand](IDEA-028-articulated-drone-test-stand.md): retain the articulated lattice fixture and modular ground-test concept. [Reference card commit](https://github.com/dronemaker-alt/aesir-idea-catalog/commit/ab9198aa20073f8ccbe40b25fce9431d4ccbe362). | [Discovery reel](https://www.instagram.com/share/GW36_2EkC); owner-provided screenshot showing 82 N. | **RAW** — verify fixture purpose, available design files and what 82 N represents before design or testing. |

## Verified Operational Milestones

Operational milestones are distinct from idea cards: evidence-backed demonstrations, with limitations and next tests clearly identified.

| Date | Milestone | Verified scope | Next gate |
|---|---|---|---|
| 2026-10-24 | [First Æsir local AI compute node and three-node commissioning](milestones/MILESTONE-2026-10-24-first-local-ai-compute-node.md) | Recommissioned OptiPlex; Linux Mint; authenticated SSH chain; XRDP; 20-PDF path manifest task; Qwen3 0.6B CPU-only reply; separately verified eSpeak speech | Read-only document-content librarian proof of concept; local LLM-to-TTS integration; measured inference benchmark |
| 2026-10-24 | [Human–AI collaborative systems engineering](milestones/MILESTONE-2026-10-24-human-ai-engineering-collaboration.md) | Owner-executed, AI-guided troubleshooting loop across hardware recovery, SSH, XRDP, archive manifest, local inference, and TTS; qualitative acceleration observed, not quantitatively benchmarked | Repeat method with timed evidence logs and a read-only librarian assignment |
