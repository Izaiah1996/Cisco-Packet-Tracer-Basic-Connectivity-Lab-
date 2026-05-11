# Cisco-Packet-Tracer-Basic-Connectivity-Lab-
This project focused on building and configuring a small routed network inside Cisco Packet Tracer. The goal was to practice foundational networking concepts including static IP addressing, router configuration, static routing, interface management, and connectivity verification between multiple subnets.

The lab simulates a small multi-department office network connected through two routers.

Objectives

Configure routers and switches in Cisco Packet Tracer

Assign static IPv4 addresses to end devices and router interfaces

Create connectivity between multiple subnets

Configure static routes between routers

Verify end-to-end communication using ping tests

Practice Cisco IOS CLI navigation and interface configuration

Document network topology and interface assignments

Technologies Used

Cisco Packet Tracer

Cisco IOS CLI

Static Routing

IPv4 Addressing

Subnetting

Layer 2 Switching

Layer 3 Routing

ICMP / Ping Testing

Network Topology
Devices Used

2 Cisco 2911 Routers

2 Cisco 2960 Switches

3 PCs

Addressing Scheme
Device	Interface	IP Address	Subnet Mask
R1	G0/0	192.168.1.1	255.255.255.0
R1	G0/1	10.0.0.1	255.255.255.252
R2	G0/0	192.168.2.1	255.255.255.0
R2	G0/1	10.0.0.2	255.255.255.252
HR-PC	NIC	192.168.1.2	255.255.255.0
IT-PC	NIC	192.168.1.3	255.255.255.0
SALES-PC	NIC	192.168.2.2	255.255.255.0
Router Configuration Highlights
R1

Configured LAN interface for the 192.168.1.0/24 network

Configured point-to-point connection to R2

Added static route to the 192.168.2.0/24 network

Added interface descriptions for documentation and troubleshooting

Saved running configuration to startup configuration

R2

Configured LAN interface for the 192.168.2.0/24 network

Configured point-to-point connection to R1

Added static route to the 192.168.1.0/24 network

Added interface descriptions for documentation and troubleshooting

Saved running configuration to startup configuration

Connectivity Verification

Connectivity was verified using ICMP ping tests between routers and end devices.

Successful tests included:

R1 pinging R2 over the 10.0.0.0/30 link

HR-PC reaching the SALES-PC network

End-to-end communication between both LANs

Screenshots
Final Network Topology

<img width="1365" height="767" alt="Screenshot 2026-05-11 151706" src="https://github.com/user-attachments/assets/2c5884c9-89df-4714-8887-b8bdbaa6a7db" />


Successful Ping Verification

<img width="701" height="706" alt="Screenshot 2026-05-09 171401" src="https://github.com/user-attachments/assets/fb2b6efe-434a-4216-b367-97f5afedc7ae" />


Router Interface Configuration

<img width="699" height="707" alt="Screenshot 2026-05-11 151853" src="https://github.com/user-attachments/assets/6d0aa218-2b6f-4914-9886-d4dbf9f82537" />


Key Skills Practiced

Basic Cisco IOS navigation

Interface configuration

Static IP addressing

Static route configuration

Network troubleshooting

Connectivity testing

Topology documentation

Configuration persistence

Lessons Learned

This lab helped reinforce how routers connect separate networks and how static routing allows communication between multiple subnets. It also improved my understanding of interface configuration, CLI workflow, and troubleshooting connectivity issues inside a routed environment.

Future Improvements

Rebuild the topology using VLSM

Implement VLAN segmentation

Configure DHCP services

Add ACLs for traffic filtering

Implement OSPF dynamic routing

Add network troubleshooting scenarios
