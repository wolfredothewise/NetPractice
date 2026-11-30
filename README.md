*This project has been created as part of the 42 curriculum by vhedo-ga.*

# NetPractice

## Description

NetPractice is a hands-on introduction to computer networking. Using a simulated web interface, the goal is to fix **10 broken network diagrams** by configuring IP addresses, subnet masks, and routing tables so that every listed goal reports `OK`.

The networks are not real: they run in a local web page. The project teaches how a host decides whether to talk directly to a neighbour or hand the packet to a router, and how routers connect separate networks.

The core idea behind every level can be summarised in one sentence:

> **Every device must be on the correct subnet, subnets must never overlap, and every device must know where to send traffic it cannot deliver itself (the gateway).**

---

## Instructions

### Running the training interface

1. Download and extract the project archive into any folder.
2. Run the launcher script from that folder:
   ```bash
   ./run.sh
   ```
   This starts a local web server and opens the interface in your browser.
3. If `run.sh` fails, start the server manually and open the page yourself:
   ```bash
   python3 -m http.server 49242
   # then open http://localhost:49242 (port can be changed)
   ```
4. Enter your login (`vhedo-ga`) in the login field. **This is essential**: it generates your personal configuration, and the exported files are tied to it.
5. Alternatively, use the **evaluation** tab to generate random configurations (same type of levels as in the defense).

### Using the interface

- Only the **unshaded (white) fields** can be edited. Grey fields are locked.
- **[Check again]** validates the current configuration.
- **[Get my config]** downloads the configuration of the current level.
- When a level passes, a **[Next level]** button appears.
- The **logs** at the bottom explain why a goal fails (missing gateway, invalid IP, wrong host reached, etc.). Read them first.

### Exporting and submitting

- Before moving to the next level, always click **[Get my config]**.
- Submit **10 exported configuration files (one per level)** at the **root of the Git repository**, plus this `README.md`.
- Double-check the file names before pushing.

### Defense

- Three random levels must be solved in a limited time.
- No external tools are allowed. A simple calculator such as `bc` is tolerated, and that is the limit. This is why the CIDR table and the quick-calculation method below must be memorised.

---

## Golden Rule: networks must NOT overlap

This is the most common source of errors, so it comes first.

**A router connects several networks, and it has one interface per network.** Because the router *separates* networks, the address range of one interface must never intersect with the range of any other interface of the same router, or of any other network in the diagram.

- If two ranges overlap, the router can no longer tell which interface a packet belongs to: they would be, in practice, **the same network**.
- The more networks a diagram has, the smaller each one must be (longer prefix, e.g. `/28`) so that all of them fit without colliding.
- Networks are separated **by routers**; a switch never separates networks.

### How to check for overlap

1. For each network, compute its **first address (network ID)** and **last address (broadcast)**.
2. Write each as an interval `[start, end]`.
3. Two networks overlap if their intervals share **any** address.

Example inside a parent block `164.10.20.0/26` (addresses `.0` to `.63`) split into `/28` blocks of 16:

| Block | Network ID | Usable range | Broadcast |
|-------|-----------|--------------|-----------|
| 1 | 164.10.20.0/28 | .1 - .14 | .15 |
| 2 | 164.10.20.16/28 | .17 - .30 | .31 |
| 3 | 164.10.20.32/28 | .33 - .46 | .47 |
| 4 | 164.10.20.48/28 | .49 - .62 | .63 |

Four non-overlapping `/28` networks fit exactly inside one `/26`. Each link or LAN gets its own block.

---

## Core Concepts

### IP address (IPv4)

A 32-bit number written as 4 octets (8 bits each), e.g. `192.168.1.10`. It identifies a network interface and has two parts:

- **Network part**: identifies the "neighbourhood" (the subnet).
- **Host part**: identifies the "neighbour" inside that subnet.

### Subnet mask / CIDR

The mask says where the network part ends and the host part begins.

- Bits set to `1` = **network** (fixed).
- Bits set to `0` = **host** (variable).
- CIDR notation `/N` means "the first N bits are the network part". `/24` = `255.255.255.0`.

### Quick CIDR table (memorise from /24 onwards)

| CIDR | Host bits | Subnets per /24 | Usable hosts | Decimal mask | Block size (jump) |
|------|-----------|-----------------|--------------|--------------|-------------------|
| /24 | 8 | 1 | 254 | 255.255.255.0 | 256 |
| /25 | 7 | 2 | 126 | 255.255.255.128 | 128 |
| /26 | 6 | 4 | 62 | 255.255.255.192 | 64 |
| /27 | 5 | 8 | 30 | 255.255.255.224 | 32 |
| /28 | 4 | 16 | 14 | 255.255.255.240 | 16 |
| /29 | 3 | 32 | 6 | 255.255.255.248 | 8 |
| /30 | 2 | 64 | 2 | 255.255.255.252 | 4 |

**Usable hosts = 2^H - 2**, where H is the number of host bits (minus the network ID and the broadcast).

### Network ID and broadcast

- **Network ID**: the **first** address of the block. It names the subnet and **cannot** be assigned to a device.
- **Broadcast**: the **last** address of the block. A packet sent there reaches **every** host in the subnet. It **cannot** be assigned to a device.
- Usable range: from network ID + 1 to broadcast - 1.
- The values `0` and `255` are only special as network/broadcast when the block actually starts or ends there (e.g. in a `/24`). In a `/25`, for instance, `.128` is a network ID and `.127` is a broadcast.

Example: `192.168.1.0/26` (block of 64)
- Network ID: `192.168.1.0`
- Broadcast: `192.168.1.63`
- Usable: `.1` to `.62`
- Next subnet starts at `.64`

### Fast calculation method (no tools)

1. Find the **interesting octet** (the one where the mask is neither 255 nor 0).
2. **Block size = 256 - mask value in that octet** (mask `.192` -> 64).
3. **Network ID** = largest multiple of the block size that is <= the IP's octet.
4. **Broadcast** = next network ID - 1.

Example: `78.106.68.227/25` -> mask `.128`, block 128. Multiples: 0, 128, 256. 227 falls in `128-255`, so the network is `78.106.68.128`, broadcast `78.106.68.255`, usable `.129 - .254`.

The `/25` split in two halves: `0-127` (usable 1-126) and `128-255` (usable 129-254).

### Private vs. public ranges

| Range | CIDR | Use |
|-------|------|-----|
| 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 | Private |
| 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 | Private |
| 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 | Private |
| 127.0.0.0 - 127.255.255.255 | 127.0.0.0/8 | **Loopback (localhost)** |

`127.0.0.0/8` is reserved for loopback and must **never** be assigned to an interface that routes traffic.

---

## Devices

### Host (client / server)

An end device (PC, web server...) with one interface, one IP, one mask and a routing table that normally contains a single default route pointing to its gateway.

### Switch

- Works at **OSI layer 2** (data link). It forwards frames inside **one** network and does **not** route.
- It has no IP in these exercises and cannot read "maps" between networks.
- **Everything connected to the same switch must be in the exact same subnet and share the same mask**, otherwise the devices are invisible to each other.

### Router

- Works at **OSI layer 3** (network). It **connects different networks** and forwards packets between them.
- It has **one interface per network** it connects, each with its own IP and mask.
- Its interfaces must belong to **different, non-overlapping subnets**.
- It decides where to send a packet using its **routing table**.

### Internet (in the simulator)

A special device representing "everything else". Its routing table tells it how to reach the private networks of the diagram. Because it represents all of the Internet, it never uses a `default` route for the diagram's destinations: it needs explicit routes towards the subnet of the target interface.

---

## Routing and Gateways

### How a host decides

When a host wants to send a packet, it asks:

> *Is the destination IP inside my own subnet?* (IP + mask)

- **YES** -> deliver it directly (through the switch or the cable). The gateway is **not** used.
- **NO** -> hand it to the **gateway** (the router) and let the router find the path.

### Routing table fields

```
Destination  =>  Next hop
0.0.0.0/0    =>  93.198.14.253
```

- **Destination**: the network the rule applies to. `0.0.0.0/0` (also written `default`) is the wildcard that means "every IP that exists": the **default route**.
- **Next hop** (gateway): the IP of the **next router** to which responsibility for the packet is passed. Think of it as "the central post office".
- **Reading `=>`**: "if the destination is not known / matches this destination, give it to this next hop, and let it find the way".
- Rules are applied **from most specific to most general**. If nothing more specific matches, the packet falls into the default route.

### The next hop must be reachable

The next hop IP must be on a network **directly connected** to the device that uses it (same subnet as one of its interfaces). A gateway on a different subnet cannot be reached.

### Practical example

A PC at `192.168.1.10/24`:

1. **Local traffic**: printer at `192.168.1.20`. Same subnet -> sent directly via the switch. No gateway involved.
2. **External traffic**: Google at `142.250.184.46`. Not in `192.168.1.0/24` -> the PC applies `0.0.0.0/0` and hands the packet to its next hop, the home router `192.168.1.1`. From there, the router decides how to send it out to the Internet.

---

## Golden Rules (cheat sheet)

1. **Two machines not in the exact same subnet cannot talk directly.** They must go through a gateway (router).
2. **Routing is bidirectional.** If you configure the way there but the destination side does not know the way back, the connection fails.
3. **`127.0.0.0/8` is loopback only.** Never assign it to a routed interface.
4. **Network ID is always the first IP of the block and broadcast always the last.** Neither can be assigned to a device.
5. **`/25` (mask `.128`) cuts the network in two halves:** `0-127` and `128-255`.
6. **A switch does not route.** Everything on it shares the same subnet and mask.
7. **CIDR is division by halves:** `/24` = 256 IPs, `/25` = 128, `/26` = 64, `/27` = 32, `/28` = 16.
8. **Point-to-point links** (a direct cable between two interfaces, e.g. router to router): **both** interfaces must belong to the **same subnet**, with the same mask. Otherwise the cable is useless.
9. **If a device's fields are locked (grey), adapt yours.** Change the IP/mask of the editable device so it fits into the locked subnet, never the other way around.
10. **A router cannot have two interfaces in the same or overlapping subnets.**
11. **More networks = smaller subnets.** Divide the available block until nothing overlaps.

---

## Level-by-level notes

| Level | Topic | Key idea |
|-------|-------|----------|
| 1 - 3 | Direct connections and switch | Same network, same mask. Everything on a switch shares one subnet. |
| 4 | First router | No overlap between the networks of different router interfaces. |
| 5 | Gateway | Hosts in different subnets need a default route to the router's interface on **their own** subnet. |
| 6 | Internet | The host's gateway is the router interface in its subnet; the router's default route points towards the Internet side; the Internet device needs an explicit route towards the host's subnet (not `default`, because "default" would mean all the Internet). |
| 7 | Multiple gateways | Several routers in a row. Each router-to-router link is a point-to-point subnet shared by **both** interfaces (e.g. R12 and R21 must share the same network and mask). No overlap between any of the networks. |
| 8 | Internet + gateways | A parent block (e.g. `/26`) must be subdivided into smaller blocks (e.g. `/28`) for each LAN and each link. A router may need **two routes**: one for an internal network behind another router and a default route to the Internet. The Internet's route must point to the whole parent block. |
| 9 | Big problems | Combines everything: switch + several routers + Internet + explicit and default routes. Draw every subnet's `[start, end]` before filling any field. |
| 10 | Final level | Same toolkit; apply the checklist below methodically. |

### Method to solve any level

1. **List every network** in the diagram: each switch/LAN and each cable between two routers is one network.
2. For each network, decide a **prefix** (mask) large enough for the devices in it.
3. Assign **non-overlapping blocks**; write down network ID, usable range and broadcast.
4. Assign **IPs** (never the network ID nor broadcast) and the **same mask** to all interfaces of a network.
5. Set each host's **default route** to the router interface that sits in its own subnet.
6. Set each router's **routes**: specific routes for networks behind other routers, default route towards the Internet side.
7. Check that the **Internet** device has routes back to the diagram's networks (routing is bidirectional).
8. Click **[Check again]**, read the logs, adjust.

### Self-check questions

Before clicking **[Check again]**, ask yourself:

- Do two interfaces of the same router share, or overlap, a range?
- Is the next hop of every route inside a subnet the device is directly connected to?
- Do all devices on each switch share the same network ID and mask?
- Are both ends of every router-to-router cable in the same subnet?
- Did I accidentally assign a network ID or a broadcast address to a device?
- Would a reply packet know how to get back to its origin?

---

## Resources

### Networking concepts studied

- **TCP/IP addressing** (IPv4 structure, network part vs. host part)
- **Subnet masks and CIDR notation**
- **Network ID, broadcast and usable host range**
- **Subnetting** and splitting a block into smaller, non-overlapping subnets
- **Default gateway** and **default route** (`0.0.0.0/0`)
- **Routing tables** (destination, next hop, route specificity)
- **Routers and switches**, and the difference between routing and switching
- **OSI model** layers (switch at layer 2, router at layer 3)
- **Private address ranges** and the **loopback** block
- **Point-to-point links** between routers
- Network **overlap** and why routers need separate subnets

### References

- RFC 791 - Internet Protocol: https://www.rfc-editor.org/rfc/rfc791
- RFC 1918 - Address Allocation for Private Internets: https://www.rfc-editor.org/rfc/rfc1918
- RFC 4632 - Classless Inter-domain Routing (CIDR): https://www.rfc-editor.org/rfc/rfc4632
- RFC 1122 - Requirements for Internet Hosts: https://www.rfc-editor.org/rfc/rfc1122
- Cloudflare Learning Center - What is a subnet / default gateway: https://www.cloudflare.com/learning/
- Practical subnetting tutorials and CIDR calculators (used only for studying, never during evaluation)

### Use of AI

AI was used to help **organise and write this README** from my own handwritten notes and screenshots (structuring sections, translating from Spanish to English, and formatting tables). The network levels themselves were solved by me in the training interface, and all AI-generated content was reviewed and checked against my own understanding of the concepts.

---

## Glossary

| Term | Meaning |
|------|---------|
| **IP** | Logical address of a network interface. |
| **Mask** | Defines which bits of the IP belong to the network. |
| **Subnet** | A block of addresses that share the same network part. |
| **Network ID** | First address of a subnet (names the network). |
| **Broadcast** | Last address of a subnet (reaches all hosts). |
| **Host** | An end device. |
| **Switch** | Layer 2 device that connects devices within one network. |
| **Router** | Layer 3 device that connects different networks. |
| **Gateway** | The router IP a host uses to leave its own subnet. |
| **Default route** | `0.0.0.0/0` / `default`: the rule for all destinations not matched by a more specific route. |
| **Next hop** | The next router in the path to which a packet is handed. |
| **Interface** | A network connection point on a device (a router has several). |
| **Overlap** | Two address ranges that share at least one address. Forbidden between router interfaces. |
| **Loopback** | `127.0.0.0/8`, the device talking to itself (localhost). |
| **Point-to-point** | A direct link between exactly two interfaces, both in the same subnet. |
