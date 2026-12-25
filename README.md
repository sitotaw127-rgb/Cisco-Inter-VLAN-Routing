# Departmental Network Segmentation & Inter-VLAN Routing (Router-on-a-Stick)
## 📌 Project Overview
This project demonstrates the design, configuration, and verification of a segmented enterprise local area network (LAN) using **Cisco Packet Tracer**. To improve network security, broadcast containment, and manageability, two departments—**IT (VLAN 10)** and **HR (VLAN 20)**—are logically separated at Layer 2 and connected via **Inter-VLAN Routing (Router-on-a-Stick)** at Layer 3.
## 🛠️ Technologies & Protocols Used
* **Simulation Tool:** Cisco Packet Tracer
* **Devices:** Cisco 2911 Router (`R1`), Cisco 2960-24TT Switch (`SW1`), End-User PCs
* **Networking Concepts:**
  * VLANs (Virtual Local Area Networks)
  * IEEE 802.1Q Trunking
  * Inter-VLAN Routing (Sub-interfaces & Encapsulation)
  * ICMP Connectivity Testing (`ping`) & ARP Troubleshooting
## 🗺️ Network Topology
![Network Topology](topology.png)
## 📊 IP Addressing & VLAN Scheme
| Device | Interface | VLAN | Department | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 (Router)** | `Gig0/0.10` | VLAN 10 | IT | `192.168.10.1` | `255.255.255.0` | N/A |
| **R1 (Router)** | `Gig0/0.20` | VLAN 20 | HR | `192.168.20.1` | `255.255.255.0` | N/A |
| **SW1 (Switch)** | `Fa0/1` (Access) | VLAN 10 | IT | N/A | N/A | N/A |
| **SW1 (Switch)** | `Fa0/2` (Access) | VLAN 20 | HR | N/A | N/A | N/A |
| **SW1 (Switch)** | `Gig0/1` (Trunk) | Native/All | Uplinks to R1 | N/A | N/A | N/A |
| **PC0** | `FastEthernet0` | VLAN 10 | IT | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| **PC1** | `FastEthernet0` | VLAN 20 | HR | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
## ⚙️ Key Configuration Highlights
### Switch Configuration (`SW1`)
* Created `VLAN 10` (IT) and `VLAN 20` (HR).
* Assigned `FastEthernet0/1` and `FastEthernet0/2` as static access ports for their respective VLANs.
* Configured `GigabitEthernet0/1` as an **802.1Q Trunk** port carrying traffic for multiple VLANs to the router.
*(See full configuration in [`switch-config.txt`](switch-config.txt))*
### Router Configuration (`R1`)
* Enabled the physical uplink interface (`GigabitEthernet0/0`).
* Created logical sub-interfaces (`Gig0/0.10` and `Gig0/0.20`) with `encapsulation dot1Q` matching each VLAN ID and assigned default gateway IP addresses.
*(See full configuration in [`router-config.txt`](router-config.txt))*
## ✅ Verification & Testing
End-to-end connectivity across different subnets was verified using ICMP `ping` from **PC0 (IT - `192.168.10.10`)** to **PC1 (HR - `192.168.20.10`)**.
![Ping Verification Test](ping-test.png)
## 📂 Repository Files
* [`inter-vlan-routing.pkt`](inter-vlan-routing.pkt) — Cisco Packet Tracer simulation file.
* [`router-config.txt`](router-config.txt) — Complete running configuration for `R1`.
* [`switch-config.txt`](switch-config.txt) — Complete running configuration for `SW1`.
* [`topology.png`](topology.png) — Screenshot of the network diagram.
* [`ping-test.png`](ping-test.png) — Screenshot of successful cross-VLAN ping results.
