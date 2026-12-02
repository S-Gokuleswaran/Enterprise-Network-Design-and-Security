# Enterprise Network Design, Implementation and Security

## Project Overview

This project demonstrates the design, implementation, configuration and testing of a multi-site enterprise network using **Cisco Packet Tracer 9.0**.

The network connects a Headquarters (HQ) in Chennai with a Branch Office in Bangalore and a simulated Internet Service Provider (ISP). It incorporates VLAN segmentation, inter-VLAN routing, redundancy, dynamic routing, network security controls, firewall configuration and internal network services.

## Network Architecture

The simulated enterprise network consists of:

- Headquarters network with multiple departmental VLANs.
- Branch office network connected through an HQ router.
- Redundant multilayer core switches.
- Access switches for HR, Finance, IT and Administration.
- Cisco ASA firewall between the HQ router and ISP.
- Internal DHCP, DNS, Web and FTP services.
- Simulated external Internet server.

## Technologies and Devices

| Component | Technology / Device |
|---|---|
| Network simulator | Cisco Packet Tracer 9.0 |
| Core switching | Cisco Catalyst 3650 multilayer switches |
| Access switching | Cisco Catalyst 2960 switches |
| Routing | Cisco 2911 routers |
| Firewall | Cisco ASA 5505 |
| Routing protocol | OSPF |
| Gateway redundancy | HSRP |
| Link aggregation | LACP EtherChannel |
| Spanning Tree | PVST |
| Network management | SSH |
| Network services | DHCP, DNS, HTTP, FTP |
| Security | ACLs, Port Security, NAT/PAT, ASA inspection |

## VLAN and IP Addressing Plan

| VLAN | Department / Purpose | Network |
|---|---|---|
| 10 | HR | 192.168.10.0/24 |
| 20 | Finance | 192.168.20.0/24 |
| 30 | IT | 192.168.30.0/24 |
| 40 | Administration | 192.168.40.0/24 |
| 50 | Servers | 192.168.50.0/24 |
| 99 | Management | 192.168.99.0/24 |
| — | Branch LAN | 192.168.60.0/24 |

The HQ departmental VLANs use HSRP virtual gateway addresses ending in `.254`.

## Network Services

The internal server network provides:

| Service | Server IP |
|---|---|
| DHCP and DNS | 192.168.50.10 |
| Web | 192.168.50.20 |
| FTP | 192.168.50.30 |

DHCP relay is configured on the relevant core-switch VLAN interfaces to forward DHCP requests to the central DHCP server.

DNS is configured with the internal hostname:

`www.eswartech.local`

## Routing and Redundancy

### OSPF

OSPF Area 0 is configured between the HQ router, branch router and primary core multilayer switch.

Router IDs:

- R-HQ: `1.1.1.1`
- R-BRANCH: `2.2.2.2`
- CORE-SW1: `3.3.3.3`

The management VLAN 99 is intentionally not advertised through OSPF.

### HSRP

HSRP provides redundant default gateways for the departmental and server VLANs.

- CORE-SW1: Priority 110, preferred active gateway.
- CORE-SW2: Default priority 100, standby gateway.
- Virtual gateway addresses: `.254` in the respective VLAN subnets.

HSRP failover was tested by taking the primary core switch offline and verifying that the secondary switch became active.

### EtherChannel and Spanning Tree

- LACP EtherChannel is configured between CORE-SW1 and CORE-SW2.
- PVST is used for Layer 2 loop prevention.
- CORE-SW1 is configured as the primary spanning-tree root.
- CORE-SW2 is configured as the secondary root.

## Network Security

The project implements multiple network security controls:

- Departmental extended ACLs to restrict selected inter-department communication.
- Port security with sticky MAC address learning and Restrict violation mode on selected departmental PC ports.
- SSH version 2 for secure device management on configured routers and switches.
- VLAN segmentation to separate departments, servers and management traffic.
- Cisco ASA firewall separating the enterprise network from the simulated ISP.
- Dynamic NAT/PAT for internal network connectivity to the outside.
- HTTP and ICMP inspection through the ASA global inspection policy.

ACLs are applied inbound on selected departmental access-switch PC ports. They should not be interpreted as symmetric restrictions on every network interface.

## Firewall and Internet Connectivity

The Cisco ASA 5505 is positioned between R-HQ and R-ISP.

The firewall configuration includes:

- Inside interface: `203.0.113.2/30`
- Outside interface: `203.0.113.5/30`
- Default route through R-ISP: `203.0.113.6`
- Internal return route through R-HQ: `203.0.113.1`
- Dynamic interface NAT for `192.168.0.0/16`
- HTTP and ICMP inspection

The simulated external server uses:

`198.51.100.10`

External HTTP connectivity was tested from an HQ HR PC and a branch laptop.

## Testing and Verification

The following implementation checks and connectivity tests were performed during the project:

| Test | Result |
|---|---|
| DHCP address assignment | Verified |
| Internal DNS resolution | Verified |
| Internal HTTP service | Verified |
| FTP service access | Verified |
| OSPF neighbor formation | Verified |
| HSRP active/standby operation | Verified |
| HSRP failover | Verified |
| LACP EtherChannel operation | Verified |
| EtherChannel member failure/recovery | Verified |
| PVST root primary/secondary roles | Verified |
| Departmental ACL behavior | Tested |
| Port security configuration | Verified |
| SSH management configuration | Verified |
| ASA NAT/PAT operation | Verified |
| External HTTP connectivity | Verified |
| External ICMP connectivity | Verified |

## Repository Structure

```text
Enterprise-Network-Design-and-Security/
│
├── Packet-Tracer/
│   └── Enterprise-Network-Design-and-Security.pkt
│
├── Configurations/
│   ├── R-HQ.txt
│   ├── R-BRANCH.txt
│   ├── R-ISP.txt
│   ├── CORE-SW1.txt
│   ├── CORE-SW2.txt
│   ├── SW-HR.txt
│   ├── SW-FINANCE.txt
│   ├── SW-IT.txt
│   ├── SW-ADMIN.txt
│   └── ASA-Firewall.txt
│
├── Documentation/
│
├── Screenshots/
│   └── 01-Network-Topology.png
│
└── README.md
```

## How to Use

1. Clone or download this repository.
2. Open Cisco Packet Tracer 9.0 or a compatible version.
3. Navigate to the `Packet-Tracer` folder.
4. Open the `.pkt` project file.
5. Explore the topology, device configurations and network services.
6. Refer to the `Configurations` folder for individual device configurations.

## Project Purpose

The objective of this project is to gain practical experience in enterprise network design, Cisco device configuration, routing and switching, network redundancy, access control, firewall implementation and connectivity troubleshooting.

**Project Title:** Enterprise Network Design, Implementation and Security

**Simulation Tool:** Cisco Packet Tracer 9.0
