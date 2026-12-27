# Deep-Learning-Network-Intrusion-Detection
Cisco Packet Tracer experiment for Network Intrusion Detection research

Project Overview

This repository contains the Cisco Packet Tracer experiment performed as part of our research paper, "Deep Learning for Network Intrusion Detection."

Experimental Setup

The simulated network contains:

- 1 Cisco Router (2911)
- 1 Switch (2960)
- 3 PCs (PC0, PC1, PC2)
- 1 Server

Experiment Objectives

- Establish communication between PCs and the server.
- Test network connectivity using ping.
- Configure an Access Control List (ACL).
- Block communication from unauthorized PC2 to the server.
- Verify that PC0 and PC1 can still communicate with the server.

IP Configuration

Device| IP Address
Router G0/0| 192.168.1.1
Router G0/1| 192.168.2.1
PC0| 192.168.1.10
PC1| 192.168.1.11
PC2| 192.168.1.12
Server| 192.168.2.10

ACL Configuration

access-list 101 deny ip host 192.168.1.12 host 192.168.2.10
access-list 101 permit ip any any
interface gigabitEthernet 0/1
ip access-group 101 out

Results

- PC0 successfully communicated with the server.
- PC1 successfully communicated with the server.
- PC2 was blocked from communicating with the server.

Files

- Network_Topology.pkt: Packet Tracer simulation.
- Screenshots: Evidence of the experiment and its results.

Important Note

This Packet Tracer simulation demonstrates basic network communication and ACL-based traffic filtering. It does not train or execute an actual Deep Learning model.
