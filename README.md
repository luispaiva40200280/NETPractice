*This project has been created as part of the 42 curriculum by lpaiva.*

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

   The script starts the local training server and opens the interface in a browser. If it does not open automatically, follow the script's output to open the local page.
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

| CIDR | Subnet mask | Usable host addresses* |
| --- | --- | ---: |
| `/24` | `255.255.255.0` | 254 |
| `/26` | `255.255.255.192` | 62 |
| `/30` | `255.255.255.252` | 2 |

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

The last three reference topologies combine multiple LANs, routers, gateways, and Internet reachability. Their address patterns contain ranges and shared placeholders (for example `[a]`, `[b]`, or `[1-254]`), so the exact addresses can vary. Treat the descriptions below as a way to reason through the topology—not as a fixed answer key. In each level, trust the live interface's editable fields and **Check again** results.

| Level | Topology and objectives | A sensible way to solve it |
| --- | --- | --- |
| **8** | Two end hosts connect through separate interfaces on a transit router; a gateway router connects that transit network to the Internet. The objectives include host-to-host and host-to-Internet reachability. | Start with each directly connected pair: put each host and its router interface in the same subnet, using the required fixed prefix where one is given. Configure the hosts' gateways to their local router interfaces. Then make the transit routers' connected link addresses compatible, add a route from the gateway router to the remote host LAN via the transit router, and verify that the transit router has a return/default path toward the gateway router. Check Internet-facing routes last. |
| **9** | A switch joins two hosts on one LAN. Two routers connect that LAN, another routed link, and separate host networks; the objectives combine local, cross-router, and Internet reachability. | Give the switch-connected hosts and the LAN-facing router interface addresses in the same subnet. Configure each host's default gateway to that interface. Next, make the inter-router link addresses share a subnet, then route each remote LAN through the adjacent router. Keep routes specific to the destination network and confirm that the return routes exist. Finally check the Internet-bound path and the Internet-side routes. |
| **10** | A switch connects two hosts to one router LAN. A second router links that router to another host LAN and the Internet; the objectives check reachability across these segments. | First align the two switch-connected hosts with the router's LAN interface and configure their gateways. Then align the inter-router interfaces and configure the second router's host-LAN interface and that host's gateway. Ensure routes cover the remote LANs and that the Internet-facing route is present. For every objective, trace the path forward and back; a host-to-host test can fail even when the outbound route alone looks correct. |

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
├── NetPract_subject.pdf
├── media/
│   ├── file_handling_3.webp
│   ├── tcp-layers.webp
│   └── working-of-tcp.webp
└── confgurations_levels_js/
    ├── intro.js
    ├── level1.js ... level10.js
    ├── show.js
    └── sim.js
```

The JavaScript files describe/reference the level topologies. The spelling `confgurations_levels_js` is the directory name as it exists in this repository.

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

AI was used as a supplementary aid to organize and improve this documentation, clarify networking explanations, and review subnetting concepts. AI-generated material was checked against the project subject and repository content. The level walkthroughs describe a reasoning approach rather than guaranteeing a single configuration for randomized exercises. The learner remains responsible for understanding and validating all submitted work, consistent with the subject's guidance on peer review and responsible AI use.
