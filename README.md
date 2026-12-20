<div align="center">

# Oil Skimmer RC Boat — Mechatronics & Marine Oil Recovery Prototype

**B.Sc. Mechatronics Engineering Graduation Project (Class of 2024 · Grade: Excellent) — Sponsored by CMRDI (Egypt).**

[![Status](https://img.shields.io/badge/Status-Prototyped_%26_Water_Tested-16a34a?style=flat-square)](#)
[![Domain](https://img.shields.io/badge/Domain-Mechatronics_%7C_Marine_Robotics-0b1b36?style=flat-square)](#)
[![Hardware](https://img.shields.io/badge/Hardware-ESP32_%2B_ESP32--CAM-ffb32c?style=flat-square)](#)
[![Sponsor](https://img.shields.io/badge/Sponsor-CMRDI_Egypt-2563eb?style=flat-square)](#)

*Architecture & Systems Integration Showcase documenting the mechanical oil-recovery design, ESP32 teleoperation pipeline, and real-world water-basin prototype testing.*

</div>

---

## Problem & Motivation

Surface oil spills in harbors, marinas, and industrial water basins require localized physical recovery without introducing chemical dispersants. Heavy industrial skimmers are expensive to deploy for small-to-medium spills, whereas a compact remotely operated surface vessel enables safe operator-distanced skimming and live visual inspection.

---

## Systems Architecture

```mermaid
graph TD
    A[Operator Control Interface] -->|Wireless Teleoperation| B(ESP32 Control Unit)
    B --> C[Dual Motor Drivers — Propulsion]
    B --> D[Skimmer Actuator — Recovery Mechanism]
    B --> E[ESP32-CAM — Live Video Feed]

    E -->|Real-Time Stream| A
    C --> F[Marine Thrusters]
    D --> G[Oleophilic Oil Recovery Drum / Belt]
    G --> H[(On-Board Collection Tank)]
```

---

## Engineering Highlights

- **Cyber-Physical Integration:** Combined mechanical hull fabrication, oleophilic surface oil recovery, propulsion motor control, and wireless telemetry into a single working prototype.
- **Remote Operation & Live Vision:** ESP32 microcontroller paired with `ESP32-CAM` for live operator video feedback and remote navigation over water.
- **Physical Testing:** Built, wired, and water-tested end-to-end as the Mechatronics Engineering graduation project (**Excellent** graduation project grade), supported by the **Central Metallurgical Research & Development Institute (CMRDI)** in Egypt.

---

## Connection to Current Work

This hardware-to-software foundation directly shapes my Applied AI work today at **[Nisronix](https://nisronix.com)** — focusing on deterministic, field-ready engineering systems across edge vision (`robovai-ocr`), offline document intelligence (`arabic-pdf-rag`), and industrial automation.

---

<div align="center">

Built by **[Mohamed Shaban](https://github.com/m0shaban)** — Applied AI & Mechatronics Engineer ([nisronix.com](https://nisronix.com))

</div>
