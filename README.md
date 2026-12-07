# OSPF-Stubby-area-Totally-Stub-RIP
# Multi-Area OSPF & RIP Redistribution with Stub, Totally Stubby Areas & Route Summarization

## 📌 Overview
This project presents a simulated enterprise network topology in **Cisco Packet Tracer** combining **Multi-Area OSPF** on the left side with **RIP** on the right side via **Mutual Route Redistribution**. The lab highlights OSPF area optimization by implementing a **Stub Area**, a **Totally Stubby Area**, and **Route Summarization** on the Area Border Routers (ABRs) to reduce routing table sizes and minimize processing/memory overhead on cost-effective internal routers.

---

## 🖼️ Network Topology
![image](image.png)

---

## 🛠️ What Was Implemented
* **Network Hardware & Cabling:** Built using **Cisco 2911 routers** (equipped with **HWIC-2T** serial interface cards for WAN links), **Cisco 2960 switches** for local access switching, and standard **PCs** as end devices. Used **Serial cables** for inter-router WAN links and **Copper Straight-Through cables** to connect routers to switches and switches to end devices.
* **Multi-Area OSPF & RIP:** Configured **OSPF** across multiple areas (`Area 0` backbone, `Area 1` as a **Stub Area**, and `Area 2` as a **Totally Stubby Area**) on the left side, and **RIPv2** across the right side.
* **Route Redistribution (ASBR):** Configured bidirectional **redistribution** between **OSPF** and **RIP** on the **ASBR** router so routes from both routing domains are exchanged seamlessly across the network.
* **Stub, Totally Stubby Areas & Route Summarization (ABRs):** Configured **Stub** and **Totally Stubby** areas along with **route summarization** on the **ABR** routers to block unnecessary external and inter-area routing updates, keeping routing tables compact and reducing resource load on lower-spec internal routers.

---

## 📂 Configurations & Lab Files
* **Full Device Configurations:** If you want to check the detailed CLI configurations for all routers, you can view them in the separate configuration file here: 👉 [config](./config.txt)
* **Packet Tracer File:** The `.pkt` simulation file is hosted separately outside this repository.

---

## 📂 Configurations & Lab Files
* **Full Device Configurations:** If you want to check the detailed CLI configurations for all routers, you can view them in the separate configuration file here: 👉 [config](./config.txt)
* **Packet Tracer File:** The `.pkt` simulation file is hosted separately outside this repository.
