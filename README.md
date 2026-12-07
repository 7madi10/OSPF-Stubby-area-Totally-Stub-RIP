# OSPF-Stubby-area-Totally-Stub-RIP
# Multi-Protocol Routing Lab: RIPv2 and Multi-Area OSPF with Route Redistribution

A Cisco Packet Tracer lab that connects a **RIPv2 domain** and a **multi-area OSPF domain** through a single redistribution router. The OSPF side uses a **stub area** and a **totally stubby area**, with **route summarization** at the area border routers.

> **Skills demonstrated:** IP address planning, serial WAN links (DCE/DTE clocking), RIPv2, single-process multi-area OSPF, stub and totally stubby areas, inter-area route summarization, and two-way redistribution between RIP and OSPF.

---

## Table of Contents
1. [Lab Objectives](#lab-objectives)
2. [Network Topology](#network-topology)
3. [Device Roles](#device-roles)
4. [IP Addressing Plan](#ip-addressing-plan)
5. [Design Overview](#design-overview)
6. [Configuration Walkthrough](#configuration-walkthrough)
7. [How Routes Flow Between Domains](#how-routes-flow-between-domains)
8. [Verification and Testing](#verification-and-testing)
9. [Observations and Possible Improvements](#observations-and-possible-improvements)
10. [Repository Contents](#repository-contents)
11. [How to Run the Lab](#how-to-run-the-lab)

---

## Lab Objectives
- Build a routed network of **8 routers** using serial WAN links and Gigabit LAN interfaces.
- Run **RIP version 2** in one part of the network and **OSPF** in another.
- Split the OSPF domain into **three areas** (Area 0, Area 1, Area 2) and reduce routing-table size with **stub** and **totally stubby** areas.
- Use **`area range`** to summarize LAN prefixes at the ABRs.
- Configure **two-way redistribution** on an ASBR so both domains can reach each other.

## Network Topology

![Network Topology](images/topology.png)

*(Screenshot from Cisco Packet Tracer. The text diagram below shows the same router-level topology.)*

The lab uses **Cisco 2911 routers**, connected by serial links, and one **2960-24TT switch with one PC** on each LAN. The drawing groups the routers by routing domain: **RIP** on the right, **OSPF area 0** at the top, **area 1 (stub)** on the left and **area 2 (totally stubby)** in the middle.

```mermaid
graph LR
    subgraph RIP["RIPv2 Domain"]
        R2["R2<br/>LAN 192.168.100.0/24"]
        R3["R3<br/>LAN 192.168.102.0/24"]
        R1["R1"]
    end

    subgraph A0["OSPF Area 0 (Backbone)"]
        R4["R4 (ASBR)"]
    end

    subgraph A2["OSPF Area 2 (Totally Stubby)"]
        R6["R6<br/>LANs 192.168.1-3.0/24"]
    end

    subgraph A1["OSPF Area 1 (Stub)"]
        R8["R8<br/>LANs 172.16.1-3.0/24"]
    end

    R5["R5 (ABR)"]
    R7["R7 (ABR)"]

    R2 ---|"192.168.101.0/24"| R1
    R3 ---|"192.168.103.0/24"| R1
    R1 ---|"192.168.104.0/24"| R4
    R4 ---|"10.10.9.0/24"| R5
    R5 ---|"10.10.10.0/24"| R6
    R4 ---|"10.10.8.0/24"| R7
    R7 ---|"10.10.7.0/24"| R8
```

## Device Roles

| Router | Role | Protocols | Notes |
|--------|------|-----------|-------|
| **R1** | RIP hub router | RIPv2 | Connects R2, R3 and R4 |
| **R2** | RIP edge router | RIPv2 | Hosts LAN `192.168.100.0/24` |
| **R3** | RIP edge router | RIPv2 | Hosts LAN `192.168.102.0/24` |
| **R4** | **ASBR** and backbone router | OSPF (Area 0) and RIPv2 | Redistributes between RIP and OSPF |
| **R5** | **ABR**, Area 0 and Area 2 | OSPF | Totally stubby ABR, summarizes `192.168.0.0/22` |
| **R6** | Internal router, Area 2 | OSPF | Hosts LANs `192.168.1.0/24`, `192.168.2.0/24`, `192.168.3.0/24` |
| **R7** | **ABR**, Area 0 and Area 1 | OSPF | Stub ABR, summarizes `172.16.0.0/22` |
| **R8** | Internal router, Area 1 | OSPF | Hosts LANs `172.16.1.0/24`, `172.16.2.0/24`, `172.16.3.0/24` |

## IP Addressing Plan

All links and LANs use a `/24` mask (`255.255.255.0`).

### Point-to-point serial links

| Link | Subnet | Side A | Side B |
|------|--------|--------|--------|
| R1 to R2 | `192.168.101.0/24` | R1 S0/0/0 `.1` | R2 S0/0/0 `.2` (DCE) |
| R1 to R3 | `192.168.103.0/24` | R1 S0/0/1 `.1` | R3 S0/0/0 `.2` (DCE) |
| R1 to R4 | `192.168.104.0/24` | R1 S0/1/0 `.1` | R4 S0/0/0 `.2` (DCE) |
| R4 to R5 | `10.10.9.0/24` | R4 S0/0/1 `.1` | R5 S0/0/0 `.2` (DCE) |
| R4 to R7 | `10.10.8.0/24` | R4 S0/1/0 `.1` | R7 S0/0/0 `.2` (DCE) |
| R5 to R6 | `10.10.10.0/24` | R5 S0/0/1 `.1` | R6 S0/0/0 `.2` (DCE) |
| R7 to R8 | `10.10.7.0/24` | R7 S0/0/1 `.1` | R8 S0/0/0 `.2` (DCE) |

### LAN segments

| Router | Interface | Network | Gateway IP |
|--------|-----------|---------|-----------|
| R2 | Gi0/0 | `192.168.100.0/24` | `192.168.100.1` |
| R3 | Gi0/0 | `192.168.102.0/24` | `192.168.102.1` |
| R6 | Gi0/0 | `192.168.1.0/24` | `192.168.1.1` |
| R6 | Gi0/1 | `192.168.2.0/24` | `192.168.2.1` |
| R6 | Gi0/2 | `192.168.3.0/24` | `192.168.3.1` |
| R8 | Gi0/0 | `172.16.1.0/24` | `172.16.1.1` |
| R8 | Gi0/1 | `172.16.2.0/24` | `172.16.2.1` |
| R8 | Gi0/2 | `172.16.3.0/24` | `172.16.3.1` |

### End devices

Each LAN has one 2960-24TT switch (router to switch on Fa0/1, PC to switch on Fa0/2) and one PC. The PC's default gateway is the router interface listed in the LAN table above.

| LAN | PC IP address | Default gateway |
|-----|---------------|-----------------|
| R2 LAN | `192.168.100.2/24` | `192.168.100.1` |
| R3 LAN | `192.168.102.2/24` | `192.168.102.1` |
| R6 Gi0/0 | `192.168.1.2/24` | `192.168.1.1` |
| R6 Gi0/1 | `192.168.2.2/24` | `192.168.2.1` |
| R6 Gi0/2 | `192.168.3.2/24` | `192.168.3.1` |
| R8 Gi0/0 | `172.16.1.2/24` | `172.16.1.1` |
| R8 Gi0/1 | `172.16.2.2/24` | `172.16.2.1` |
| R8 Gi0/2 | `172.16.3.2/24` | `172.16.3.1` |

## Design Overview

The network has two routing domains joined at **R4**.

**1. RIPv2 domain (R1, R2, R3, plus R4's `192.168.104.0` link)**
A simple distance-vector region. R1 sits in the middle and learns the LANs of R2 and R3.

**2. OSPF domain (process 1)**

| Area | Type | Routers | Purpose |
|------|------|---------|---------|
| **Area 0** | Backbone | R4, R5 (backbone side), R7 (backbone side) | Core of the OSPF domain |
| **Area 1** | **Stub** | R7 (ABR), R8 | Blocks external (RIP) routes; keeps inter-area routes |
| **Area 2** | **Totally stubby** | R5 (ABR), R6 | Blocks external and inter-area routes; only a default route is received |

**3. Redistribution point: R4**
R4 runs OSPF and RIP at the same time and exchanges routes between them, so hosts in either domain can reach hosts in the other.

## Configuration Walkthrough

The full device configuration is in [`config.txt`](config.txt). The sections below explain the important parts.

### 1. Interfaces and clocking
Serial links need a clock on one end. Interfaces with `clock rate 2000000` are the **DCE** ends:
```
interface Serial0/0/0
 ip address 192.168.101.2 255.255.255.0
 clock rate 2000000
```
Unused interfaces are left with `no ip address` and `shutdown` so they stay inactive and cannot form unintended neighbors.

### 2. RIPv2 on R1, R2 and R3
```
router rip
 version 2
 network 192.168.101.0
 network 192.168.103.0
 network 192.168.104.0
 no auto-summary
```
- `version 2` enables classless routing updates (subnet masks are carried).
- `no auto-summary` stops RIP from summarizing at classful boundaries.
- Each `network` statement enables RIP on the matching connected interface.

### 3. OSPF on R4 (backbone and ASBR)
```
router ospf 1
 log-adjacency-changes
 redistribute rip subnets
 network 10.10.8.0 0.0.0.255 area 0
 network 10.10.9.0 0.0.0.255 area 0
 network 192.168.104.0 0.0.0.255 area 0
```
- `redistribute rip subnets` injects the RIP routes into OSPF as external routes. The `subnets` keyword ensures subnetted (non-classful) prefixes are included.
- `log-adjacency-changes` logs neighbor up/down events, which helps with troubleshooting.

### 4. RIP on R4 (the other half of redistribution)
```
router rip
 version 2
 redistribute ospf 1 metric 1
 network 192.168.104.0
```
- `redistribute ospf 1 metric 1` advertises OSPF-learned routes into RIP with a hop-count metric of 1. RIP has no native way to translate OSPF costs, so a seed metric is required.

### 5. Totally stubby Area 2 (R5 as ABR, R6 as internal router)
R5:
```
router ospf 1
 area 2 range 192.168.0.0 255.255.252.0
 area 2 stub no-summary
 network 10.10.10.0 0.0.0.255 area 2
 network 10.10.9.0 0.0.0.255 area 0
```
R6:
```
router ospf 1
 area 2 stub no-summary
 network 10.10.10.0 0.0.0.255 area 2
 network 192.168.1.0 0.0.0.255 area 2
 network 192.168.2.0 0.0.0.255 area 2
 network 192.168.3.0 0.0.0.255 area 2
```
- `area 2 stub no-summary` on the ABR (R5) turns Area 2 into a **totally stubby area**: no external (Type 5) routes and no inter-area (Type 3) routes enter it. R5 sends a single **default route** instead.
- `area 2 stub` on R6 is required so both routers agree on the stub flag; otherwise the OSPF adjacency would not form.
- `area 2 range 192.168.0.0 255.255.252.0` summarizes the three Area 2 LANs (`192.168.1.0` to `192.168.3.0`) into one `192.168.0.0/22` advertisement toward Area 0.

### 6. Stub Area 1 (R7 as ABR, R8 as internal router)
R7:
```
router ospf 1
 area 1 range 172.16.0.0 255.255.252.0
 area 1 stub
 network 10.10.7.0 0.0.0.255 area 1
 network 10.10.8.0 0.0.0.255 area 0
```
R8:
```
router ospf 1
 area 1 stub
 network 172.16.1.0 0.0.0.255 area 1
 network 172.16.2.0 0.0.0.255 area 1
 network 172.16.3.0 0.0.0.255 area 1
 network 10.10.7.0 0.0.0.255 area 1
```
- `area 1 stub` blocks external routes (the redistributed RIP routes) but still lets inter-area routes in, along with a default route.
- `area 1 range 172.16.0.0 255.255.252.0` summarizes the three Area 1 LANs into `172.16.0.0/22` toward the backbone.

### 7. Wildcard masks
OSPF `network` statements use wildcard masks. `0.0.0.255` matches any address in a `/24`, so `network 10.10.9.0 0.0.0.255 area 0` places any interface in `10.10.9.0/24` into Area 0.

## How Routes Flow Between Domains

| From | To | Mechanism |
|------|----|-----------|
| RIP LANs (`192.168.100.0`, `192.168.102.0`, and the RIP links) | OSPF areas | R4 redistributes RIP into OSPF as external routes. Area 0 sees them; stub areas receive a **default route** instead. |
| OSPF networks (`10.10.x.0`, `172.16.0.0/22`, `192.168.0.0/22`) | RIP routers | R4 redistributes OSPF into RIP with metric 1, so R1, R2 and R3 learn the OSPF summaries. |
| Area 1 hosts | RIP LANs | Follow the default route from R7 to R4, which holds the RIP routes. |
| Area 2 hosts | Anything else | Follow the single default route from R5. |

## Verification and Testing

Run these in the Packet Tracer CLI to confirm the design works.

**Neighbor adjacencies**
```
R4# show ip ospf neighbor
R5# show ip ospf neighbor
R7# show ip ospf neighbor
```
Expected: R4 has neighbors R5 and R7; R5 has R4 and R6; R7 has R4 and R8, all in `FULL` state.

**Routing tables**
```
R1# show ip route          ! look for R (RIP) routes, including the OSPF summaries
R4# show ip route          ! look for both R and O routes, plus O E2 (redistributed RIP)
R6# show ip route          ! totally stubby: connected routes plus a single O*IA default
R8# show ip route          ! stub: inter-area (O IA) routes plus an O*IA default, no O E2
```

**Protocol and area details**
```
R5# show ip protocols
R5# show ip ospf
R6# show ip ospf
```
Confirm that Area 2 is reported as a stub area on R5 and R6, and that R5 and R7 show as area border routers.

**End-to-end connectivity (ping and traceroute)**
```
PC 192.168.100.2 > ping 172.16.1.2         ! RIP LAN to Area 1
PC 172.16.1.2    > ping 192.168.1.2        ! Area 1 to Area 2
PC 192.168.1.2   > ping 192.168.102.2      ! Area 2 to the RIP domain
PC 192.168.100.2 > ping 192.168.102.2      ! RIP LAN to RIP LAN (through R1)
PC 192.168.1.2   > tracert 172.16.1.2      ! shows the path through R6, R5, R4, R7, R8
```

## Observations and Possible Improvements

These points were noticed while reviewing the configuration and are worth including as lessons learned:

1. **`no auto-summary` is missing on R3 and on R4's RIP process.** It is configured on R1 and R2. Adding it everywhere keeps RIPv2 behavior consistent across the domain.
2. **Passive interfaces.** LAN-facing interfaces (for example R2 Gi0/0 and R8's Gigabit ports) do not need to send routing updates. `passive-interface` would reduce unnecessary protocol traffic and improve security.
3. **R4's `192.168.104.0` link runs both OSPF and RIP.** R1 only speaks RIP, so the OSPF hellos on that link go unanswered. Making that interface passive for OSPF would avoid this.
4. **Router IDs.** No explicit `router-id` is set, so OSPF picks the highest interface IP. Configuring a loopback or an explicit router ID makes the network more predictable.
5. **No redundancy.** Each branch is a single path. Adding a second link between areas would let you explore OSPF path selection and failover.
6. **No authentication.** RIPv2 and OSPF both support authentication, which would be a good extension for a security-focused version of this lab.

## Repository Contents

```
.
├── README.md          # This documentation
├── config.txt         # Interface and routing configuration for R1 to R8
└── images/
    └── topology.png   # Packet Tracer topology screenshot
```

> **Packet Tracer file (`.pkt`):** the project file is attached separately and is not stored in this repository.

## How to Run the Lab

1. Install **Cisco Packet Tracer**.
2. Get the Packet Tracer project file (`.pkt`), which is attached separately, and open it. Alternatively, build the topology from `images/topology.png` using eight **2911 routers** (add serial modules such as HWIC-2T or HWIC-4T where needed), plus eight **2960-24TT switches** and eight PCs, one of each per LAN.
3. If you build it by hand, connect the devices with serial DCE/DTE cables following the [IP Addressing Plan](#ip-addressing-plan). Make sure the DCE end of each link matches the `clock rate` shown in the configuration.
4. Paste each router's section from `config.txt` into its CLI in privileged EXEC / global configuration mode.
5. Set the PC addresses and gateways from the [End devices](#end-devices) table, then run the [verification tests](#verification-and-testing).

## Tools
- Cisco Packet Tracer
- Protocols: RIPv2, OSPFv2
- Concepts: route redistribution, stub and totally stubby areas, route summarization

## Author
**Mohammed Hassan**, Telecommunications Engineer (CCNA, CCNP in progress)
[LinkedIn](https://www.linkedin.com/in/mohammed-hassan-01961821a)

---

## 📂 Configurations & Lab Files
* **Full Device Configurations:** If you want to check the detailed CLI configurations for all routers, you can view them in the separate configuration file here: 👉 [config](./config.txt)
* **Packet Tracer File:** The `.pkt` simulation file is hosted separately outside this repository.
