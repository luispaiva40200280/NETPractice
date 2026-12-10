*This project has been created as part of the 42 curriculum by lpaiva.*

# NetPractice

🌐 **Discover the basics of networking**

## Table of Contents
- [Description](#description)
- [Instructions](#instructions)
- [Networking Concepts Covered](#networking-concepts-covered)
  - [Network Types (LAN, MAN, WAN)](#network-types-lan-man-wan)
  - [IP Addressing & Packets](#ip-addressing--packets)
  - [TCP/IP & OSI Models](#tcpip--osi-models)
  - [Subnetting & VLSM](#subnetting--vlsm)
  - [Network Devices & Routing](#network-devices--routing)
- [Resources](#resources)
  - [AI Usage](#ai-usage)

---

## Description

**NetPractice** is a practical system administration and networking project within the 42 curriculum consisting of 10 progressive levels designed to build foundational competence in troubleshooting and configuring small-scale TCP/IP networks. Each level presents a simulated, misconfigured network topology in which communication between specific hosts or external networks fails until all addressing and routing parameters are properly resolved.

> **Note:** The networks used in this project are **simulated** and entirely fictional—no real-world IP ranges or infrastructure are involved.

Across the 10 progressive exercises, the following core configuration tasks are performed:
- Assigning valid, non-overlapping IPv4 host addresses to client workstations and router interfaces.
- Calculating subnet masks and CIDR prefix lengths (`/8` through `/30`) to properly segment broadcast domains.
- Configuring default gateways on end hosts so outbound traffic reaches local routers.
- Resolving static routing table entries and next-hop IP addresses across multi-hop router topologies.
- Interconnecting separate Local Area Networks (LANs) across Layer 2 switches and Layer 3 routers to establish end-to-end connectivity.

---

## Instructions

### Launching the Training Interface
1. Download and extract the official NetPractice training archive provided on the 42 intranet into your working directory.
2. Launch the local web-based training interface by opening `index.html` directly in a web browser (or via your local launcher script, e.g., `./run.sh`).
3. Enter your 42 login (`lpaiva`) when prompted by the interface so exported configurations are properly tagged.

### Workflow & Exporting Configurations
1. Select a level (`Level 1` through `Level 10`) and inspect the network topology, pre-filled read-only fields, and connectivity goals.
2. Populate all editable fields—interface IPv4 addresses, subnet masks, default gateways, and router routing tables (`Destination` and `Next Hop`).
3. Click **Check again** to validate packet traversal across every required path. Once all connectivity checks display **`OK`**, click **Get my config** to export and download the solved configuration file for that level.

### Repository & Submission Requirements
- All 10 exported configuration files—one per solved level, named `level1.json` through `level10.json`—must be placed directly at the root of the Git repository for evaluation (alongside any README assets such as `media/` if included).
- During the 42 peer-evaluation defense, evaluators verify your understanding of subnetting, binary masks, and routing logic live on randomized, newly generated instances of the levels.

---

## Networking Concepts Covered

### Network Types (LAN, MAN, WAN)
A network allows computers and devices to connect and communicate over wired or wireless media. Networks are categorized by geographical scale and architectural design:

<p align="center">
  <img src="file_handling_3.webp" alt="Comparison of LAN, MAN, and WAN Network Types" width="650">
</p>

- **LAN (Local Area Network):** A high-speed network confined to a localized physical area (such as an office, home, or single subnet) interconnected via switches. Every individual subnet segment in NetPractice represents a LAN.
- **MAN (Metropolitan Area Network):** A network spanning a city or large campus that interconnects multiple LANs.
- **WAN (Wide Area Network):** A geographically dispersed network spanning regions or continents—such as the public Internet—interconnecting LANs and MANs through routers.

### IP Addressing & Packets
- **Internet Protocol (IP):** A set of rules governing how data packets are addressed and routed across interconnected networks so information reaches the intended destination.
- **IPv4 Structure:** A 32-bit logical address written in dotted-decimal notation across four 8-bit octets ranging from `0` to `255` (e.g., `193.178.233.12`), divided by a subnet mask into a **Network ID** (identifying the subnet) and a **Host ID** (identifying a specific interface on that subnet).
- **Public vs. Private IPv4 Ranges:** Private address blocks defined in RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`) are reserved for internal local networks and are not directly routable on the public Internet, whereas public IPv4 addresses are globally unique and routable across WANs.
- **Packet Switching:** Data transmitted across IP networks is broken into **packets**, each consisting of a **header** (containing source/destination IP addresses and control metadata) and a **payload** (the actual data being delivered).

<p align="center">
  <img src="working-of-tcp.webp" alt="Working of TCP/IP Packet Encapsulation and Transmission" width="650">
</p>

### TCP/IP & OSI Models
Understanding how data is encapsulated and forwarded across network boundaries requires distinguishing between the protocol layers governing local switching and inter-network routing:
- **OSI (Open Systems Interconnection) Model:** A 7-layer conceptual framework (Physical, Data Link, Network, Transport, Session, Presentation, Application) used to standardize and troubleshoot network communication.
- **TCP/IP Model:** The practical 4-layer architecture powering the modern Internet:

<div style="display: flex; align-items: center; gap: 20px; flex-wrap: wrap;">
  <img src="tcp-layers.webp" alt="TCP/IP 4-Layer Architecture" width="320">
  <div>
    <p><strong>1. Application Layer:</strong> Acts as a bridge between user applications and lower network layers, handling data formatting and high-level protocols (HTTP, DNS, SSH).</p>
    <p><strong>2. Transport Layer (OSI Layer 4):</strong> Ensures end-to-end host communication, segmentation, ordering, and error recovery using <strong>TCP</strong> (connection-oriented, reliable) or <strong>UDP</strong> (connectionless, low-overhead).</p>
    <p><strong>3. Internet Layer (OSI Layer 3):</strong> Responsible for logical IPv4 addressing, packet encapsulation, and path selection across distinct IP networks via routers.</p>
    <p><strong>4. Network Access / Link Layer (OSI Layers 1–2):</strong> Governs physical transmission and node-to-node frame delivery within the same local broadcast domain using MAC addresses, cables, and Layer 2 switches.</p>
  </div>
</div>

### Subnetting & VLSM
- **Subnet Masks & CIDR Notation:** A 32-bit bitmask (e.g., `255.255.255.0` or `/24`) in which contiguous leading `1` bits denote the **Network ID** and trailing `0` bits denote the **Host ID**. Comparing the network portion of two IP addresses determines whether communication is direct (same LAN) or must traverse a router.
- **Address Boundaries & Usable Hosts:** Within any subnet, the lowest address (all host bits `0`) is reserved as the **Network Address**, and the highest address (all host bits `1`) is reserved as the **Broadcast Address**. For a prefix length `/n`, the number of assignable host addresses is $2^{(32 - n)} - 2$.
- **Variable Length Subnet Masking (VLSM):** Dividing an IP address space into subnets of varying sizes (different prefix lengths, such as `/24` for large host segments and `/30` for point-to-point router links) to allocate addresses efficiently, reduce broadcast traffic, and prevent address overlap between adjacent networks.

### Network Devices & Routing
- **Layer 2 Switches:** Operate within a single subnet/LAN, forwarding Ethernet frames strictly between directly connected devices on the same IP network without altering IP headers or crossing subnet boundaries.
- **Layer 3 Routers:** Interconnect two or more distinct IP networks. Each router interface belongs to a different subnet and acts as the **Default Gateway** for hosts on that local segment.
- **Routing Tables & Next-Hop Resolution:** When a packet's destination IP lies outside a host's local subnet, the host forwards it to its default gateway. Routers inspect the destination IP against their routing table (matching longest prefix first, falling back to the `0.0.0.0/0` default route) and forward the packet to the specified **Next-Hop** router interface—which must reside on a directly connected subnet—until the packet reaches its destination LAN.

---

## Resources

- [Introduction of a Router – GeeksforGeeks](https://www.geeksforgeeks.org/introduction-of-a-router/)
- [TCP/IP Model – GeeksforGeeks](https://www.geeksforgeeks.org/tcp-ip-model/)
- [What is Internet Protocol (IP)? – GeeksforGeeks](https://www.geeksforgeeks.org/what-is-internet-protocol-ip/)
- [Role of Subnet Mask – GeeksforGeeks](https://www.geeksforgeeks.org/role-of-subnet-mask/)
- [Introduction of Variable Length Subnet Mask (VLSM) – GeeksforGeeks](https://www.geeksforgeeks.org/introduction-of-variable-length-subnet-mask-vlsm/)
- [Types of Area Networks: LAN, MAN and WAN – GeeksforGeeks](https://www.geeksforgeeks.org/types-of-area-networks-lan-man-and-wan/)
- [Basics of Computer Networking – GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/basics-computer-networking/)
- [Packet Switching and Delays in Computer Network – GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/packet-switching-and-delays-in-computer-network/)
- [NetPractice: An Intro to IP Addresses and Subnets (Thuggonaut) – YouTube](https://www.youtube.com/watch?v=xQ6wK_uN98M)

### AI Usage
AI tools were used during this project strictly as a supplementary learning and documentation aid—specifically for verifying binary-to-decimal subnet mask boundary calculations, double-checking multi-hop routing table logic, and structuring this `README.md` documentation. All network configurations and subnet designs were solved and validated independently inside the NetPractice interface.
