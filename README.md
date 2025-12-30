# BRAC University Campus Network Architecture 🌐

A high-availability, hierarchical network design implemented in **Cisco Packet Tracer**. This project demonstrates advanced **VLSM (Variable Length Subnet Masking)**, hybrid routing strategies (**RIPv2 & Static**), and fault-tolerant redundancy through **Floating Static Routes**.

## 🚀 Technical Highlights
- **Architecture:** Hub-and-Spoke Topology with a centralized Core (Central Administration).
- **Routing Logic:** Hybrid implementation utilizing RIPv2 for dynamic reachability and Static Routing for optimized inter-departmental links.
- **High Availability:** Automated failover using Floating Static Routes (AD manipulation).
- **Security & Efficiency:** Passive interface configuration and specialized IP Helper (DHCP Relay) services.

---

## 🏗️ Network Design & Subnetting (VLSM)
The network utilizes a Class B private block (`172.16.0.0/16`), optimized via VLSM to satisfy specific host requirements while minimizing IP wastage.

| Department | Hosts Needed | Subnet | Mask | CIDR |
| :--- | :--- | :--- | :--- | :--- |
| **Central Admin (CA)** | 1800 | `172.16.0.0` | `255.255.248.0` | `/21` |
| **CSE Dept** | 800 | `172.16.8.0` | `255.255.252.0` | `/22` |
| **BBS Dept** | 450 | `172.16.12.0` | `255.255.254.0` | `/23` |
| **EEE Dept** | 200 | `172.16.14.0` | `255.255.255.0` | `/24` |
| **Library (LSS)** | 120 | `172.16.15.0` | `255.255.255.128` | `/25` |
| **P2P Links** | 2 each | `172.16.15.128`| `255.255.255.252` | `/30` |

---

## 🛠️ Implementation Details

### 1. Core Routing Policy
In compliance with campus security standards, all non-local inter-departmental communication is routed through the **Central Administration (CA)** core. This centralizes traffic monitoring and service access (DNS, DHCP, Web).

### 2. Redundancy (Floating Static Routes)
To ensure 99.9% uptime, a **Floating Static Route** is configured between CA and EEE. 
- **Primary Path:** RIPv2 (Administrative Distance: 120).
- **Backup Path:** Static Route via BBS (Administrative Distance: 150).
- **Result:** The backup route "floats" into the routing table only upon primary link failure, providing a seamless bi-directional failover mechanism.

### 3. Traffic Optimization
Direct static links are established between **CSE ↔ BBS** and **EEE ↔ LSS**. These "shortcuts" bypass the CA core for specific departmental data exchanges, reducing core latency and CPU overhead.

### 4. Enterprise Best Practices
- **No Default Routes:** Strict specific-prefix routing ensures deterministic traffic flow.
- **DHCP Relay:** Configured `ip helper-address` on branch routers to facilitate centralized IP management.
- **Passive Interfaces:** Enabled on all LAN-facing ports to mitigate RIP broadcast traffic and enhance security.

---

## 🔍 Verification & Testing
The network's integrity was verified through multi-hop `tracert` analysis.

**Example Trace (EEE ↔ CSE):**
1. `172.16.14.1` (Local Gateway)
2. `172.16.15.137` (CA Core Router) - *Verifies Core Transit Requirement*
3. `172.16.15.130` (CSE Router)
4. `172.16.8.2` (Destination PC)

---

## 💻 Setup Instructions
1. Open the `.pkt` file in **Cisco Packet Tracer (v8.0+)**.
2. Wait for RIP convergence (approx. 30-60 seconds).
3. Verify connectivity using the desktop terminal in any departmental PC:
   ```bash
   ping 172.16.0.2  # Ping Web Server
   tracert 172.16.8.2 # Trace route to CSE