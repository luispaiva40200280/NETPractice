*This project has been created as part of the 42 **curriculum** by lpaiva.*

<div align="center">

# NetPractice

**Learn networking by building, inspecting, and troubleshooting small IPv4 networks.**

[About](#about) · [Getting started](#getting-started) · [Network notes](#networking-notes) · [Levels 8–10](#levels-8-to-10) · [Submission](#submission) · [Resources](#resources)

</div>

---

## About

NetPractice is a practical networking exercise from the 42 curriculum. The goal is to make each simulated network work by configuring IP addresses, subnet masks, gateways, and routes. The training interface has **10 progressively challenging levels** and reports whether the required devices can reach one another.

This repository contains the project subject, networking reference notes, media assets, and JavaScript level definitions. The definitions in `confgurations_levels_js/` describe network topologies and use placeholders for randomized address values; they are not a replacement for the ten exported configuration files required for submission.

> **Scope:** The networks are simulated. Changes made in the training interface do not configure real devices or infrastructure.

## Getting started

### Launch the training interface

1. Download the official NetPractice archive from the 42 project page and extract it.
2. Open a terminal in the extracted directory and run:

   ```bash
   ./run.sh
   ```

*  If the “run.sh” script does not function properly, you can access the project manually by:

```bash
python3 -m http.server 49242” (you may change the port number) 
```

 +  Then in your web browser navigate to the URL ==🟢`“http://localhost:49242”`== (or any other port you may have chosen).

+ The script starts the local training server and opens the interface in a browser. If it does not open automatically, follow the script's output to open the local page.
3. Enter your 42 login to associate exported configurations with your account. Use the **Evaluation** tab to generate randomized practice networks.

> The training archive and `run.sh` are provided through the 42 project page; they are not included in this repository.

### Solve and export a level

1. Select a level and read its connectivity objectives.
2. Inspect the topology, identify which fields are editable, and configure the addresses, masks, gateways, and routes needed to meet the objectives.
3. Select **Check again** to test the network. Use the on-screen logs to diagnose failures.
4. When the level is solved, use **Get my config** to download its configuration. Keep one exported file for each level.

## Networking notes

A good troubleshooting order is: **identify the subnet → verify local links → configure gateways → add routes → test end-to-end reachability**.

### IPv4 addressing and subnets

An IPv4 address is 32 bits, written as four decimal octets (for example, `192.168.1.10`). A subnet mask, also expressible as a CIDR prefix such as `/24`, separates the network portion of an address from its host portion.

For two devices to communicate directly through the same link, their addresses must belong to the same IP subnet. Check that each address is valid for its subnet and is not the network or broadcast address. Avoid overlapping subnets on separate router interfaces.

| CIDR  | Subnet mask       | Usable host addresses | CIDR  | Subnet mask       | Usable host addresses |
| ----- | ----------------- | :-------------------- | ----- | ----------------- | --------------------- |
| `/19` | `255.255.224.0`   | 8,190                 | `/25` | `255.255.255.128` | 126                   |
| `/20` | `255.255.240.0`   | 4,094                 | `/26` | `255.255.255.192` | 62                    |
| `/21` | `255.255.248.0`   | 2,046                 | `/27` | `255.255.255.224` | 30                    |
| `/22` | `255.255.252.0`   | 1,022                 | `/28` | `255.255.255.240` | 14                    |
| `/23` | `255.255.254.0`   | 510                   | `/29` | `255.255.255.248` | 6                     |
| `/24` | `255.255.255.0`   | 254                   | `/30` | `255.255.255.252` | 2                     |


<sub>*For conventional IPv4 subnets; special-purpose prefixes have different rules.</sub>

### Gateways, switches, and routers

- **Default gateway:** The local router interface a host sends traffic to when the destination is outside its own subnet. The gateway must be reachable on the host's local subnet.
- **Switch (Layer 2):** Forwards Ethernet frames within a local network. A switch does not normally route traffic between IP subnets.
- **Router (Layer 3):** Connects IP networks. Each router interface belongs to its connected subnet, and its routing table determines where non-local packets go next.
- **Static route:** Describes a destination network and a next hop. The next-hop address must be reachable through one of the router's directly connected networks.
- **Default route:** `0.0.0.0/0` (also shown as `default`) is used when no more specific route matches. More specific routes should take precedence.

### Packet path and protocol layers

When a host sends traffic to another subnet, it keeps the remote destination IP but sends the packet to its default gateway at the link layer. Routers then forward it hop by hop according to their routing tables. A working path needs a valid route in both directions; a return path is just as important as the outbound path.

The **OSI model** is a seven-layer reference model (Physical, Data Link, Network, Transport, Session, Presentation, Application). The **TCP/IP model** groups real-world networking functions into Link, Internet, Transport, and Application layers. NetPractice primarily exercises IP addressing and routing at the Internet/Network layer, while switches and local links introduce Link-layer behavior.

<p align="center">
  <img src="media/tcp-layers.webp" alt="The four layers of the TCP/IP model" width="560">
</p>

| Network scale | What it describes |
| --- | --- |
| **LAN** | A local network, such as a home, office, or campus segment. |
| **MAN** | A network spanning a metropolitan area or large campus. |
| **WAN** | A network spanning large geographic areas and connecting multiple local networks. |

<p align="center">
  <img src="media/file_handling_3.webp" alt="Comparison of LAN, MAN, and WAN network types" width="560">
</p>

TCP provides reliable, ordered delivery between applications; IP addresses and routes provide packet delivery between networks. These are related but distinct responsibilities.

<p align="center">
  <img src="media/working-of-tcp.webp" alt="Illustration of TCP/IP communication" width="560">
</p>

## Levels 8 to 10

The last three reference topologies combine multiple LANs, routers, gateways, and Internet reachability. Their address patterns contain ranges and shared placeholders (for example `[a]`, `[b]`, or `[1-254]`), so the exact addresses can vary. The diagrams below are derived from the `hosts`, `links`, and `ifs` entries in `confgurations_levels_js/level8.js`, `level9.js`, and `level10.js`.

### Level 8

```mermaid
flowchart LR
    I["Internet\n8.8.8.8 /16"]
    R1["R1 · gate.non-real.com\nInternet interface: 163.[a].250.12 /28"]
    R2["R2 · transit.my-isp.org\nR21: 10.0.0.2\nR22: 192.168.0.254 /24\nR23: 7.8.9.10 /18"]
    C["C · office.non-real.com\nC1: 192.168.0.1 /24"]
    D["D · home.non-real.com\nD1: 7.9.10.11 /28"]

    I --- R1
    R1 --- R2
    R2 --- C
    R2 --- D

    C -. "Goal: C ↔ D" .- D
    C -. "Goal: C ↔ Internet" .- I
    D -. "Goal: D ↔ Internet" .- I
```

+ __Topology overview:__ A two-router linear chain separating two local stub networks (office.non-real.com and home.non-real.com) from the external Internet node. R2 acts as the local distribution router directly attached to both end hosts, while R1 acts as the edge gateway bridging the internal transit link to the Internet.

+ __Connectivity objectives:__
	+ Local inter-LAN communication between `host C and host D through R2`.
	+ External reachability between both internal hosts `(C and D)` and the `Internet node` across both `routers`.

__Key architectural focus:__

+ __Directly connected segment alignment:__ Each stub network `(C–R2 and D–R2)` and the inter-router transit link `(R1–R2)` forms an independent broadcast domain requiring compatible network boundaries and non-overlapping address spaces.

+ __Asymmetric subnet boundaries:__ The two stub LAN's behind `R2` differ in host capacity, requiring careful verification of mask boundaries so each router interface falls inside the valid usable host range of its attached network.

+ __Multi-hop forwarding and return paths:__ While `R2` has direct visibility into both local LAN's for `C ↔ D` traffic, Internet-bound packets require an outbound path from `R2 through R1`, and `R1` requires explicit return knowledge of the stub networks behind R2 so reply packets are routed back rather than dropped.

### Level 9

```mermaid
flowchart LR
    I["Internet\n163.172.250.1 /28"]
    R1["R1 · proton\nR11: LAN / switch\nR12: Internet link /28\nR13: toward R2"]
    S[("S · neutron\nLayer 2 switch")]
    A["A · meson\nA1: 192.168.[g].2 /24"]
    B["B · ion\nB1: 192.168.[h].42 /16"]
    R2["R2 · boson\nR21: toward R1 /30\nR22: 10.0.0.254 /24\nR23: 8.8.8.8 /18"]
    C["C · cation\nC1: 10.0.0.1 /24"]
    D["D · gluon\nD1: [j].[k].19.131 /26"]

    I --- R1
    R1 --- S
    S --- A
    S --- B
    R1 --- R2
    R2 --- C
    R2 --- D

    A -. "Goal: A ↔ B" .- B
    C -. "Goal: C ↔ D" .- C
```

**Topology overview:** Introduces a Layer 2 switch (`neutron`) on the `R1` (`proton`) side alongside a second router (`boson`) serving two separate stub networks (`cation` and `gluon`). `R1` connects simultaneously to the `Internet`, the switched LAN, and a point-to-point transit link to `R2`.

**Connectivity objectives:**
- Intra-LAN communication between hosts `A` (`meson`) and `B` (`ion`) across the Layer 2 switch.
- Inter-LAN communication between hosts `C` (`cation`) and `D` (`gluon`) via `R2`.
- End-to-end reachability across the inter-router transit link and out to the `Internet`

**Key architectural focus:**

- **Layer 2 broadcast domain unification:** Because `neutron` operates at the Data Link layer without routing between IP subnets, hosts `A`, `B`, and `R1`'s switch-facing interface share a single broadcast domain and must belong to the same logical subnet.
    
- **Point-to-point transit isolation:** The link connecting `R1` and `R2` carries only router-to-router transit traffic and must be isolated in its own dedicated subnet without colliding with any host LAN.
    
- **Selective static routing vs. default routes:** End hosts rely on their local router interface as a default gateway for non-local destinations, while the routers must distinguish between traffic destined for remote internal subnets (forwarded across the transit link) and external traffic (forwarded toward the Internet edge).

### Level 10

```mermaid
flowchart LR
    I["Internet\n163.172.250.1 /28"]
    R1["R1 · Router one\nR11: [a].[b].[c].1 /25\nR12: 163.172.250.12 /28\nR13: toward R2"]
    S[("S1 · Switch one\nLayer 2 switch")]
    H1["H1 · Host one\nH11: [a].[b].[c].2"]
    H2["H2 · Host two\n192.168.42.42"]
    R2["R2 · Router two\nR21: toward R1 /30\nR22: 10.0.0.254 /24\nR23: 8.8.8.8"]
    H3["H3 · Host three\n192.168.0.1 /24"]
    H4["H4 · Host four\n[a].[b].[c].131 /26"]

    I --- R1
    R1 --- S
    S --- H1
    S --- H2
    R1 --- R2
    R2 --- H3
    R2 --- H4

    H1 -. "Goal: H1 ↔ H2" .- H2
    H3 -. "Goal: H3 ↔ H4" .- H4
    H1 -. "Goal: H1 ↔ Internet" .- I
    H3 -. "Goal: H3 ↔ Internet" .- I
```

**Topology overview:** Combines every architectural element from earlier levels—an edge router (`Router one`), a Layer 2 switched LAN (`Switch one` with `Host one` and `Host two`), a point-to-point router transit link, an internal distribution router (`Router two`), two distinct stub LAN's (`Host three` and `Host four`), and external `Internet` access.

**Connectivity objectives:**
- Local switched communication between `Host one` and `Host two`.
- Router-mediated communication between `Host three` and `Host four`.
- Bidirectional reachability between internal hosts across `R1` and `R2`, as well as outbound and return access to the `Internet`.

**Key architectural focus:**

- **Preventing subnet overlap under VLSM:** Separate segments in this topology share common leading address octets while using different prefix lengths. Properly partitioning these ranges ensures that the switched LAN on `R1` and the stub LAN on `R2` occupy strictly disjoint address blocks without overlapping network or broadcast boundaries.

- **End-to-end interface consistency:** Every point-to-point link, switched segment, and host gateway must align cleanly with its directly connected router interface before inter-router routes can function.

- **Symmetric routing across multiple hops:** Traffic traversing from hosts behind `R2` to either the switched LAN on `R1` or the `Internet` passes through multiple routing decisions; both routers must hold accurate next-hop entries for remote networks as well as matching return paths for reply traffic.

### A repeatable troubleshooting checklist

1. **Read the objective and trace the path.** List every host, router interface, and link the packet must cross.
2. **Check each directly connected segment.** The two interfaces on a link must have compatible addresses and masks, without invalid or conflicting host addresses.
3. **Check each host gateway.** It must be on the host's local subnet and point to the correct router interface.
4. **Check router routes.** Confirm the destination network, prefix, and next hop; ensure the next hop is directly reachable.
5. **Check the return path.** The destination host and every router on the way back need a valid route too.
6. **Use the logs and retest.** Change one logical part at a time, then select **Check again**.

## Repository contents

```text
.
├── README.md
├── media/
│   ├── file_handling_3.webp
│   ├── tcp-layers.webp
│   └── working-of-tcp.webp
└── confgurations_levels_js/
    ├── level1.js ... level10.js
```

The JavaScript files describe/reference the level topologies and there solution are stored in `confgurations_levels_js` directory.

## Submission

- Export a configuration for **each of the 10 levels** using **Get my config** after entering your login.
- Place all ten exported files—one per level—at the **root of your Git repository**, as required by the subject. Check their names and ensure they are committed before evaluation.
- During peer evaluation, be prepared to solve **three randomly generated levels** within the allotted time and explain your networking decisions. The saved files are submitted work; understanding subnetting, gateways, and routes is essential for the live evaluation.

## Resources

### Concepts studied

IPv4 and TCP/IP addressing; subnet masks and CIDR; network and broadcast addresses; subnetting and VLSM; default gateways; packet forwarding; routing tables, next hops, and default routes; switches and routers; LAN, MAN, and WAN; and the OSI and TCP/IP models.

### Further reading

- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 9293 — Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [TCP/IP Model — GeeksforGeeks](https://www.geeksforgeeks.org/tcp-ip-model/)
- [Role of Subnet Mask — GeeksforGeeks](https://www.geeksforgeeks.org/role-of-subnet-mask/)
- [Variable Length Subnet Masking — GeeksforGeeks](https://www.geeksforgeeks.org/introduction-of-variable-length-subnet-mask-vlsm/)
- [Introduction to Routers — GeeksforGeeks](https://www.geeksforgeeks.org/introduction-of-a-router/)
- [NetPractice: An Intro to IP Addresses and Subnets — Thuggonaut (video)](https://www.youtube.com/watch?v=xQ6wK_uN98M)

### AI use

AI was used as a supplementary aid to organize and improve this documentation, clarify networking explanations, and review subnetting concepts. AI-generated material was checked against the project subject and repository content. The level walkthroughs describe a reasoning approach rather than guaranteeing a single configuration for randomized exercises.
