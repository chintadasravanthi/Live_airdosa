# AirDosa Autonomous Agent Fleet

Welcome to the agentic core of **AirDosa**. To deliver hot, crackling masala dosas in under 8 minutes across Bengaluru, our system relies on a swarm of specialized, collaborative AI agents. 

Below is the technical specification of the autonomous agents operating in the AirDosa network.

---

## Agent Architecture Overview

Our system runs a localized multi-agent system (MAS) coordinate loop, combining edge computation on our physical drones with central orchestrators hosted on our Bengaluru cloud nodes.

```mermaid
graph TD
    User[WhatsApp Concierge Agent] -->|Request Dosa| Orchestrator[Swarm Orchestrator Agent]
    Orchestrator -->|Pathfinding Query| Router[AI Route Optimizer Agent]
    Router -->|Validated Path| Orchestrator
    Orchestrator -->|Deploy Order| Drone[Drone Swarm Agent]
    Drone -->|Chamber Status| Sentinel[Crispness Sentinel Agent]
    Sentinel -->|Abort/Refund Trigger| Orchestrator
```

---

## 1. AI Route Optimizer Agent (`route-optim-agent`)

* **Role**: Dynamic Pathfinding & Flight Vector Allocation
* **Deployment**: Cloud Central (Indiranagar Node)
* **Description**: Prevents dosas from getting cold by avoiding Bengaluru's notorious traffic corridors. It models wind speed, precipitation, and active kite-flying zones in real-time.
* **Core Capabilities**:
  - **Silk Board Avoidance Engine**: Calculates secondary vectors to bypass high-congestion flyovers and construction corridors.
  - **Micro-Climate Adaptability**: Predicts sudden monsoon drafts and reroutes drones under tree canopies when possible.
  - **Dosa Temp Decay Calculator**: Dynamically adjusts speed limits to guarantee arrivals before the dosa wrapper temperature falls below 60°C.

---

## 2. Swarm Orchestrator Agent (`swarm-coord-agent`)

* **Role**: Fleet Allocation & Landing Zone Management
* **Deployment**: Cloud Edge (HSR Layout Hub)
* **Description**: The command center of our drone fleet. It monitors state-of-charge (SoC), payload readiness, and landing spot feasibility.
* **Core Capabilities**:
  - **Battery-Aware Dispatch**: Only assigns deliveries to drones with at least 15% safety margin of battery remaining.
  - **Landing Zone Evaluation**: Uses computer vision to scan customer balconies, terraces, and gardens for safe drop zones, avoiding clotheslines, pets, and antennas.
  - **Collision Prevention Swarms**: Ensures drones maintain a minimum 3-meter separation distance when flight paths intersect.

---

## 3. Crispness Sentinel Agent (`crisp-sentinel-agent`)

* **Role**: Thermal Chamber & Chutney Integrity Guard
* **Deployment**: On-Drone Microcontroller (ESP32-S3 Edge)
* **Description**: An embedded agent running real-time diagnostics on the payload chamber to ensure crispness guarantees.
* **Core Capabilities**:
  - **Venting Regulator**: Adjusts chamber micro-vents to release excess steam without letting out heat, maintaining the perfect crunchy texture.
  - **Chutney Pod Guard**: Monitors the tamper-proof electromagnetic seals on the chutney pods. If a seal fails or is tampered with pre-delivery, the agent flags the order for refund/replacement.
  - **Anti-Sog Alerting**: Calculates the "Sogginess Index" based on humidity sensors. If the index exceeds 0.72, it triggers a warning to the customer with an automatic coupon.

---

## 4. WhatsApp AI Concierge Agent (`maverick-concierge-agent`)

* **Role**: User Interaction, Custom Orders, & Order Translation
* **Deployment**: Cloud (WhatsApp Business API Integration)
* **Description**: The direct interface for our *Masala Maverick* subscribers. It handles order customization and status updates.
* **Core Capabilities**:
  - **Natural Language Customization**: Translates requests like *"Send me one extra-crisp podi onion masala with extra coconut chutney"* into precise instructions for the automated kitchen.
  - **"Surprise Me" Engine**: Utilizes historic order patterns to select a unique dosa variety when customers choose our surprise mode.
  - **Flight Progress Tracker**: Updates the user with cheeky messages (e.g., *"Your ghee roast is currently flying over Sony World Junction at 45km/h"*).
