# Lab 01: OSPF Single Area 0 – Two-Router Network Implementation

## 1. Overview

This project demonstrates the implementation of Open Shortest Path First (OSPF) dynamic routing between two Huawei routers using Huawei eNSP.

The goal is to establish OSPF adjacency between the routers and enable communication between two different Local Area Networks (LANs).

## 2. Lab Objectives

- Configure IPv4 addresses on router interfaces.
- Configure OSPF process 1 in Area 0.
- Establish OSPF neighbor adjacency.
- Advertise connected networks through OSPF.
- Verify dynamically learned routes.
- Test end-to-end connectivity between two LANs.

## 3. Network Topology

The network consists of:

- 2 Huawei routers
- 2 Ethernet switches
- 2 PCs

![OSPF Network Topology](ospf_topology.jpg)

## 4. IP Addressing Scheme

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| LAN1-RTR | GE0/0/0 | 10.0.0.1 | 255.255.255.252 |
| LAN2-RTR | GE0/0/0 | 10.0.0.2 | 255.255.255.252 |
| LAN1-RTR | GE0/0/1 | 192.168.1.254 | 255.255.255.0 |
| LAN2-RTR | GE0/0/1 | 192.168.2.254 | 255.255.255.0 |
| LAN1-PC | Ethernet | 192.168.1.1 | 255.255.255.0 |
| LAN2-PC | Ethernet | 192.168.2.1 | 255.255.255.0 |

### Default Gateways

- LAN1-PC: 192.168.1.254
- LAN2-PC: 192.168.2.254

## 5. OSPF Configuration

- OSPF Process ID: 1
- OSPF Area: 0 (0.0.0.0)

### Router IDs

- LAN1-RTR: 1.1.1.1
- LAN2-RTR: 2.2.2.2

### Advertised Networks

**LAN1-RTR**
- 10.0.0.0/30
- 192.168.1.0/24

**LAN2-RTR**
- 10.0.0.0/30
- 192.168.2.0/24

Complete router configurations are available in the `configurations/` directory.

## 6. Verification and Testing

The following tests were performed:

- OSPF neighbor adjacency successfully established.
- Both routers reached the FULL neighbor state.
- LAN1-RTR learned the LAN2 network through OSPF.
- LAN2-RTR learned the LAN1 network through OSPF.
- End-to-end connectivity was verified between the two PCs.

### Connectivity Results

| Test | Result |
|---|---|
| LAN1-PC to LAN2-PC | Successful |
| LAN2-PC to LAN1-PC | Successful |
| Packet loss | 0% |

## 7. Key Learning Outcomes

Through this practical exercise, I gained experience in:

- Huawei VRP command-line configuration.
- IPv4 addressing and subnetting.
- OSPF dynamic routing.
- OSPF neighbor formation.
- Routing table interpretation.
- Network connectivity troubleshooting.

## 8. Project Structure

- `configurations/` – Router configuration files.
- `verification/` – OSPF neighbor, routing table and connectivity test results.
- `topology.png` – Network topology created in Huawei eNSP.

## 9. Conclusion

This lab successfully demonstrates OSPF single-area routing between two Huawei routers. Both routers established FULL adjacency, exchanged routing information and enabled successful communication between two separate LAN networks.

**Status: Completed**
