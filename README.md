# In the Name of Allah, the Most Gracious, the Most Merciful

# Cisco ACL File Server Security Lab

## 📌 Project Overview

This project demonstrates the configuration and verification of Named Standard IPv4 Access Control Lists (ACLs) using Cisco Packet Tracer.

The objective of this lab was to secure a sensitive File Server by restricting unauthorized access while allowing only approved systems to communicate successfully.

This hands-on project improved my understanding of:
- Network Security
- Cisco ACL Configuration
- Traffic Filtering
- Access Control Policies
- Router Security
- Cisco IOS CLI Commands

---

# 🖥️ Network Topology

## Devices Used
- Cisco Router (R1)
- Web Server
- File Server
- PC0
- PC1
- PC2

---

# 🌐 IP Addressing Table

| Device | Interface | IP Address |
|---|---|---|
| R1 | F0/0 | 192.168.10.1 |
| R1 | F0/1 | 192.168.20.1 |
| R1 | E0/0/0 | 192.168.100.1 |
| R1 | E0/1/0 | 192.168.200.1 |
| Web Server | NIC | 192.168.100.100 |
| File Server | NIC | 192.168.200.100 |
| PC0 | NIC | 192.168.20.3 |
| PC1 | NIC | 192.168.20.4 |
| PC2 | NIC | 192.168.10.3 |

---

# 🎯 Project Objectives

## Part 1 — Configure and Apply a Named Standard ACL
- Configure a named ACL on R1
- Restrict unauthorized access to the File Server
- Allow only:
  - PC1
  - Web Server

## Part 2 — Verify ACL Implementation
- Verify ACL configuration
- Apply ACL to router interface
- Test network connectivity
- Validate packet filtering

---

# ⚙️ ACL Configuration

```bash
R1(config)# ip access-list standard File_Server_Restrictions

R1(config-std-nacl)# permit host 192.168.20.4

R1(config-std-nacl)# permit host 192.168.100.100

R1(config-std-nacl)# deny any
```

---

# 🔒 Applying ACL to Interface

```bash
R1(config-if)# ip access-group File_Server_Restrictions out
```

Applied on:
```bash
FastEthernet 0/1
```

---

# ✅ Verification Results

## Successful Outcomes
- All hosts could access the Web Server
- Only authorized systems could access the File Server
- Unauthorized traffic was denied successfully
- ACL packet matches were verified using:
  - `show access-lists`
  - `show running-config`
  - `show ip interface`

---

# 🛠️ Skills Learned

- Cisco Packet Tracer
- IPv4 Networking
- Cisco IOS CLI
- Standard ACL Configuration
- Router Interface Security
- Network Traffic Filtering
- Security Policy Enforcement
- Network Troubleshooting

---

# 🚀 Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- IPv4 Networking
- ACL Security Policies

---

# 📚 Learning Outcome

This project strengthened my practical understanding of how Access Control Lists (ACLs) are used in enterprise environments to protect sensitive resources and enforce network security policies.

---

# 👨‍💻 Author

Talha  
Aspiring Cloud Security Engineer | SOC Analyst Learner | Cybersecurity Enthusiast
