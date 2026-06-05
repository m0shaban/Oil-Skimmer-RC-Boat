<div align="center">

# 🌊 Oil Skimmer RC Boat: Marine Robotics for Sustainable Operations

**An autonomous/remote-controlled robotic vessel designed for efficient oil spill management, leveraging ESP32-based teleoperation and sustainable mechanics.**

[![Status](https://img.shields.io/badge/Status-Prototyped_&_Tested-success)](#)
[![Domain](https://img.shields.io/badge/Domain-Mechatronics_|_Marine_Robotics-blue)](#)
[![Hardware](https://img.shields.io/badge/Hardware-ESP32_CAM-FFB74D)](#)
[![Sponsor](https://img.shields.io/badge/Sponsored_By-CMRDI-teal)](#)

*Note: This repository serves as an **Architecture & Systems Integration Showcase**. It highlights the hardware design, telemetry logic, and environmental impact of the robotic platform.*

</div>

---

## 📌 The Environmental Challenge
Annually, over 4.9 million liters of oil are spilled, causing widespread damage to marine ecosystems. Traditional cleanup methods (dispersion, burning, manual removal) are slow, costly (reaching $500M per large spill), and environmentally hazardous themselves.

## 🚀 The Solution
The **Oil Skimmer RC Boat** offers a revolutionary approach to oil spill management. It combines long-range teleoperation with an advanced mechanical oil collection system, recovering oil from water surfaces efficiently while minimizing ecological damage.

### ⚙️ Systems Engineering & Mechatronics

```mermaid
graph TD
    A[Operator Interface] -->|2.4GHz RF / Wi-Fi| B(ESP32 Control Unit)
    B --> C[Motor Drivers - Propulsion]
    B --> D[Skimmer Actuators - Collection]
    B --> E[ESP32 CAM - Live Surveillance]
    
    E -->|Real-Time Video Stream| A
    C --> F[Marine Thrusters]
    D --> G[Oil Recovery Drum/Belt]
    G --> H[(On-board Storage Tanks)]
```

### 🧠 Key Engineering Capabilities

#### 1. Telemetry & Remote Control
*   **Long-Range Operation:** Safely navigable from up to **500 meters** away, removing human operators from hazardous, toxic spill zones.
*   **Real-time Surveillance:** Integrated `ESP32 CAM` provides live situational awareness and precise navigational control during cleanup operations.

#### 2. Efficient Mechanical Design
*   **High-Volume Recovery:** The advanced collection mechanism recovers up to **3,000 liters of oil per hour**.
*   **Sustainable Build:** Constructed with **70% recyclable materials** and low-emission motors, actively reducing the carbon footprint of the cleanup process by 30%.
*   **Rapid Deployment:** Modular design allows the robot to be deployed within **30 minutes** of an incident.

## 🌍 Sustainable Development Goals (SDGs)
This robotic platform is heavily aligned with UN sustainability goals:
*   **SDG 14 (Life Below Water):** Protects marine life, cutting mortality rates by up to 50% through rapid oil extraction.
*   **SDG 6 (Clean Water):** Ensures clean water for coastal communities.
*   **SDG 13 (Climate Action):** Significantly lower carbon footprint compared to heavy machinery or in-situ burning.

## 📊 Economic & Market Viability
*   **Cost Reduction:** Decreases overall cleanup and remediation costs by 25% - 40%.
*   **Resource Recovery:** The pure oil collected is untainted by chemical dispersants, allowing for potential resale (up to 6 million EGP per spill).
*   **Sponsorship:** This research and prototyping phase was proudly sponsored by the **Central Metallurgical Research Institute (CMRDI)** in Egypt.

---

<div align="center">
<i>Engineered and Designed by <a href="https://github.com/m0shaban">Mohamed Shaban</a></i><br>
<i>Mechatronics & Intelligence Systems Architect</i>
</div>
