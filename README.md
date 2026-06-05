<p align="center">
  <img src="https://raw.githubusercontent.com/MauriceBurt/Modular-Networks/main/Transparent_PNG.png" width="350"/>
</p>

# MoCo Stadium – Blackout Recovery Infrastructure Design

## ⚾ Overview

The crowd came for the game.

Modular Networks engineered everything that allowed the game to continue.

This project showcases a segmented stadium infrastructure designed to support operations before, during, and after a large-scale power disruption.

The environment simulates a sold-out baseball game between the Pittsburgh Profit Pirates and the Chicago Margin Marauders, where a city-wide blackout threatens to disrupt stadium operations.

The design focuses on:

- Guest connectivity
- Security operations
- Vendor services
- Stadium operations
- AV infrastructure
- Wireless coverage
- Power recovery planning
- Business continuity

The goal was not simply restoring connectivity.

The goal was restoring the experience.

---

## 🧭 Repository Structure

🔧 **[Configs](./Configs)**

🗺️ **[Topology](./Topology)**

📸 **[Screenshots](./Screenshots)**

🏟️ **[Floor Plan](./Floor_Plan)**

---

## 🏟️ Stadium Floor Plans

### Stadium Overview

![Stadium Overview](Floor_Plan/01_Top_Down_View.png)

### Stadium Blackout Scenario

![Blackout Scenario](Floor_Plan/02_Blackout_Scenario.png)

### Operations Recovery

![Operations Recovery](Floor_Plan/03_Normal_Operations_Continuity.png)

---

## 🧩 Network Segmentation

| VLAN | Purpose |
|------|---------|
| VLAN 10 | Guest Wi-Fi |
| VLAN 20 | Security Operations |
| VLAN 30 | Stadium Staff |
| VLAN 50 | AV Equipment |
| VLAN 60 | Vendors |
| VLAN 70 | Stadium Operations |
| VLAN 99 | Infrastructure Management |

---

## 🔐 Security Design

ACL enforcement was implemented to support operational separation throughout the venue.

Examples include:

- Guest users restricted from internal systems
- Vendors isolated from operational infrastructure
- AV equipment isolated from user networks
- Stadium operations protected from guest traffic
- Dedicated management infrastructure

---

## 🌐 Wireless Infrastructure

Dedicated wireless environments were created for:

- Guest attendees
- Security teams
- Stadium staff
- Vendors
- Stadium operations

Wireless coverage was distributed across all stadium floors to simulate a large-scale public venue.

---

## ⚡ Blackout Recovery Scenario

During the event, the stadium experiences a city-wide power outage.

The outage impacts:

- Stadium visibility
- Wireless services
- Operational monitoring
- Guest connectivity

Recovery planning allows critical services to be restored while maintaining operational coordination throughout the venue.

Recovery components include:

- UPS backup systems
- Power generators
- Segmented operational networks
- Dedicated stadium operations infrastructure
- Protected security communications

The objective is to minimize disruption and safely restore stadium services.

---

## 📐 Final Stadium Topology

![Final Topology](Screenshots/01_Final_Topology.png)

---

## 📸 Additional Technical Validation

📸 **[View Validation Screenshots](./Screenshots)**

🔧 **[View Device Configurations](./Configs)**

🗺️ **[Download Packet Tracer Topology](./Topology)**

---

## 🛠️ Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- VLAN Segmentation
- Router-on-a-Stick (ROAS)
- DHCP
- ACL Enforcement
- Wireless Segmentation
- Business Continuity Planning
- Disaster Recovery Concepts
- Canva

---

## 🎯 Outcome

This design demonstrates how Modular Networks approaches operational resilience within large public venues.

The project combines:

- Network segmentation
- Wireless infrastructure
- Access control
- Operational planning
- Recovery procedures
- Physical environment design

The focus extends beyond connectivity and into the planning required to maintain services when unexpected disruptions occur.

---

## 📦 Modular Networks

Part of the Modular Networks Design Library:

👉 https://github.com/MauriceBurt/Modular-Networks
