# Network Layer & IP Addressing — Deep Guide

> Comprehensive, technical, and practical explanation of the Network Layer, IPv4 addressing (classful & classless), subnetting, supernetting, special IPv4 addresses, IPv4 header, supporting protocols, delivery/forwarding, and routing. Includes worked examples and CLI commands.

---

## 1. The Network Layer (Layer 3) — Overview (Deep)
The **Network Layer** provides **host-to-host packet delivery across one or more networks**. It sits between the Data Link Layer (Layer 2) and the Transport Layer (Layer 4).

### Core responsibilities
- **Logical addressing** — assign and use network-layer addresses (IPv4/IPv6).
- **Forwarding** — take a packet on an incoming interface and forward it out an outgoing interface toward its destination (fast path).
- **Routing** — compute network reachability (control plane) using routing protocols and populate forwarding tables (RIB → FIB).
- **Fragmentation & reassembly** — adapt packet sizes to link MTUs when necessary (IPv4 supports fragmentation).
- **Quality of Service, TTL, Diagnostics** — TTL prevents routing loops; ICMP provides error/diagnostic messages.

### Control-plane vs Data-plane
- **Control-plane (Routing)**: protocols (OSPF, BGP, RIP, EIGRP) exchange topology information and compute best paths. The result is stored in the **Routing Information Base (RIB)**.
- **Data-plane (Forwarding)**: using the forwarding table (FIB), hardware (TCAM) or optimized software forwards packets at line rate using **Longest Prefix Match (LPM)**.

---

## 2. IPv4 Addressing — Fundamentals
IPv4 address = **32 bits**. Represented as dotted decimal `A.B.C.D`. Internally used as binary. Two conceptual parts:
- **Network prefix** (leftmost bits)
- **Host identifier** (remaining bits)

Mask/PREFIX notation:
- **Subnet mask**: `255.255.255.0` or `/24` (prefix length)
- Number of addresses in a prefix `/n` = `2^(32-n)`
- Usable hosts (commonly) = `2^(32-n) - 2` (network & broadcast excluded). Exceptions: `/31` and `/32` usage explained below.

### 2.1 Classful Addressing (Historical)
Classful addressing partitioned address space into A, B, C, D, E classes by fixed boundaries:
- **Class A**: 0.0.0.0 — 127.255.255.255 (default /8)
- **Class B**: 128.0.0.0 — 191.255.255.255 (default /16)
- **Class C**: 192.0.0.0 — 223.255.255.255 (default /24)
- **Class D**: 224.0.0.0 — 239.255.255.255 (Multicast)
- **Class E**: 240.0.0.0 — 255.255.255.255 (Reserved/experimental)

Classful is **obsolete** — wasteful and replaced by CIDR.

### 2.2 Classless Addressing — CIDR & VLSM
**CIDR** (Classless Inter-Domain Routing) uses arbitrary-length prefixes: `192.168.10.0/22`.  
**VLSM** (Variable Length Subnet Mask) allows subnets of different sizes within a parent network to optimize allocation.

**Examples:**
- `/24` → 256 addresses
- `/25` → 128 addresses
- `/26` → 64 addresses
- `/30` → 4 addresses (used often for point-to-point links)
- `/31` → 2 addresses, RFC 3021 allows /31 for point-to-point (no broadcast)
- `/32` → single host (loopbacks, host routes)

---

## 3. Subnetting — Worked examples & methods (Deep)
Subnetting divides a network into subnets by borrowing host bits into the prefix.

### 3.1 Example: Split `/24` into four `/26`
Start: `192.168.1.0/24` (256 addresses). Need 4 equal subnets → borrow 2 bits (2^2 = 4). New prefix = `/26`.  
- Block size = `2^(32-26) = 64` addresses per subnet.  
Subnets:
- `192.168.1.0/26` → hosts `.1`–`.62`, broadcast `.63`
- `192.168.1.64/26` → hosts `.65`–`.126`, broadcast `.127`
- `192.168.1.128/26` → hosts `.129`–`.190`, broadcast `.191`
- `192.168.1.192/26` → hosts `.193`–`.254`, broadcast `.255`

**How to compute:** Convert address to binary, increment the borrowed bit region by block-size increments (here 64).

### 3.2 Subnetting by host requirement (VLSM approach)
Given network `10.0.0.0/24` and requirements: 100 hosts, 50 hosts, 10 hosts:

1. Order needs descending: 100 → 50 → 10  
2. For 100 hosts: smallest prefix s.t. `2^(32-n)-2 >= 100` → 2^7 -2 = 126 ⇒ `/25` (128 addresses)  
   - Assign `10.0.0.0/25` (hosts `.1`–`.126`)  
3. Remaining block starts at `10.0.0.128`  
4. For 50 hosts: `2^6 - 2 = 62` ⇒ `/26` (64 addresses)  
   - Assign `10.0.0.128/26` (hosts `.129`–`.190`)  
5. Remaining starts at `.192`  
6. For 10 hosts: `2^4 - 2 = 14` ⇒ `/28`  
   - Assign `10.0.0.192/28` (hosts `.193`–`.206`)  
7. Continue until space exhausted.

### 3.3 Binary & shortcut methods
- To get block size: `block_size = 2^(32 - prefix)`  
- To get next subnet start: add block size to base address (in decimal on the last octet(s) or binary arithmetic).  
- Use `ipcalc` or online calculators to verify.

---

## 4. Supernetting / Route Aggregation
Supernetting aggregates contiguous prefixes into a single larger advertisement to reduce routing table entries.

### Example aggregation
Aggregate four `/24` networks from `192.168.4.0/24` to `192.168.7.0/24`:  
- Combined size = 4 * 256 = 1024 addresses → prefix `/22` (`32 - log2(1024) = 22`)  
- Result: `192.168.4.0/22` (range `192.168.4.0` — `192.168.7.255`)

**Requirements for aggregation:**
- Networks must be contiguous and properly aligned (start at boundary of aggregation block).  
- Alignment check: the network starting address in binary must have zeroes in the bits that would be aggregated away.

---

## 5. Special IPv4 Addresses — Detailed
- **Network address**: all host bits zero (e.g., `192.168.1.0/24`) — not assignable to hosts.  
- **Broadcast address**: all host bits one (e.g., `192.168.1.255/24`) — used to send to all hosts in subnet.  
- **Loopback**: `127.0.0.0/8`, commonly `127.0.0.1` — packets loop back to local host.  
- **Private addresses (RFC 1918)**:
  - `10.0.0.0/8`
  - `172.16.0.0/12`
  - `192.168.0.0/16`
  These are not routable on the public Internet and are used inside private networks.  
- **Link-local / APIPA**: `169.254.0.0/16` — auto-assigned when DHCP fails; limited to local link.  
- **Multicast**: `224.0.0.0` — `239.255.255.255` — used for group delivery. Some ranges are link-local for routing protocols or service discovery.  
- **Reserved/experimental**: `240.0.0.0/4` — generally unused in practice.  
- **Unspecified**: `0.0.0.0` — used as a source when host has no IP yet (e.g., DHCP Discover).  
- **Limited broadcast**: `255.255.255.255` — broadcast to local link only.

**Edge cases:** `/31` allowed for point-to-point (RFC 3021), `/32` host route used for identifying a single host.

---

## 6. IPv4 Header — In-depth
Minimum header size = 20 bytes (IHL = 5). With options, header increases in 32-bit words.
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+---------------------------------------------------------------+
|Version|  IHL  |Type of Service|        Total Length           |
+---------------------------------------------------------------+
|       Identification          |Flags|   Fragment Offset      |
+---------------------------------------------------------------+
|  Time to Live |   Protocol    |        Header Checksum       |
+---------------------------------------------------------------+
|                       Source Address                          |
+---------------------------------------------------------------+
|                    Destination Address                        |
+---------------------------------------------------------------+
|                    Options (if any)                           |
+---------------------------------------------------------------+


### Field deep dive
- **Version (4 bits)**: 4 for IPv4.  
- **IHL (4 bits)**: header length in 32-bit words. Min = 5 (20 bytes), Max = 15 (60 bytes).  
- **DSCP/ECN (8 bits)**: Differentiated Services Code Point (QoS) + Explicit Congestion Notification.  
- **Total Length (16 bits)**: entire datagram length (max 65535 bytes).  
- **Identification (16 bits)**: unique id for reassembly across fragments (same for all fragments of an original datagram).  
- **Flags (3 bits)**:
  - bit0: reserved (must be zero)
  - bit1: DF (Don't Fragment) — if set, router will not fragment and must drop packet and send ICMP Fragmentation Needed
  - bit2: MF (More Fragments) — set on all fragments except last
- **Fragment Offset (13 bits)**: offset in 8-byte units. Therefore, fragment payloads (except last) must be multiple of 8 bytes.  
- **TTL (8 bits)**: decremented at each hop. If TTL = 0, router drops packet and sends ICMP Time Exceeded (traceroute relies on this).  
- **Protocol (8 bits)**: identifies transport protocol (ICMP=1, TCP=6, UDP=17, etc.).  
- **Header Checksum (16 bits)**: checksum over header only. Must be recalculated if header changes (e.g., TTL).  
- **Source/Destination (32 bits each)**.  
- **Options**: e.g., Record Route, Timestamp, Security (rare in practice).

### Fragmentation rules & example
- Suppose original datagram payload = 4000 bytes, header = 20 bytes, total = 4020. Outgoing link MTU = 1500.  
- Max data per fragment = 1500 - 20 = 1480 bytes, but fragment data must be multiple of 8 bytes.  
- First fragment payload = 1480 (offset 0, MF=1)  
  - Leftover payload = 4000 - 1480 = 2520  
- Second fragment payload = 1480 (offset = 1480 / 8 = 185, MF=1)  
  - Left = 2520 - 1480 = 1040  
- Third fragment must be multiple of 8 ≤ 1040: choose 1040 (1040 / 8 = 130) → last fragment, MF=0.  
- Each fragment has same Identification, appropriate offset, and MF flag.

**Path MTU Discovery (PMTUD)**: instead of allowing fragmentation, a sender can set DF=1 and rely on ICMP "Fragmentation Needed (Type 3, Code 4)" to learn the path MTU and adjust packet sizes. Note: ICMP may be filtered causing PMTUD issues; black hole detection techniques exist.

---

## 7. Supporting Protocols of IP — Details & examples
### 7.1 ARP (Address Resolution Protocol)
- Purpose: resolve an IPv4 address to a MAC address on the same broadcast domain.  
- ARP Request: broadcast Ethernet frame (FF:FF:FF:FF:FF:FF) asking "Who has IP X?"  
- ARP Reply: unicast frame with the mapping.  
- ARP Cache: stores mappings with a TTL to avoid frequent broadcasts.  
- Proxy ARP: router answers ARP on behalf of a remote host (legacy technique).

**Commands**: `arp -a` (Windows), `ip neigh` / `arp` (Linux).

### 7.2 ICMP (Internet Control Message Protocol)
- Types: Echo (ping), Destination Unreachable, Time Exceeded, Redirect, etc.  
- `ping` uses ICMP Echo Request/Reply.  
- `traceroute` uses ICMP Time Exceeded or UDP probes depending on platform.

**Security**: ICMP can be abused (ICMP flood). Many networks rate-limit or filter some ICMP types.

### 7.3 DHCP (Dynamic Host Configuration Protocol)
- DORA: Discover → Offer → Request → Acknowledge.  
- DHCP Options convey mask, gateway, DNS, lease time, domain name, TFTP server, etc.  
- Lease renewal process: at 50% lease time client sends DHCPREQUEST to renew; if fails, uses rebinding at 87.5% lease time.

### 7.4 IGMP (Internet Group Management Protocol)
- Allows hosts to join/leave multicast groups. Routers use IGMP to manage group membership and instruct multicast routers where to forward traffic.  
- IGMPv2/v3 differences: v3 supports source-specific multicast (SSM).

### 7.5 DNS (Domain Name System)
- Application-level mapping of names → IPs. Uses UDP (port 53) usually, TCP for zone transfers or large responses.

### 7.6 NAT (Network Address Translation)
- Translates private addresses to public addresses at the border device.  
- **PAT** (Port Address Translation) allows many devices to share one public IP by tracking `(src IP, src port) → public port` mappings.  
- Issues: breaks inbound connections unless port forwarding configured; complicates protocols that embed IP addresses in payloads (FTP, SIP).

---

## 8. Delivery & Forwarding (In-depth)
### 8.1 Direct vs Indirect Delivery
- **Direct delivery**: when destination IP is on same subnet as sender; sender uses ARP to discover MAC and sends frame directly.  
- **Indirect delivery**: when destination is remote; sender forwards packet to default gateway (router), using ARP to find gateway MAC, and the router then forwards toward destination.

### 8.2 Forwarding process in router
1. Router receives Ethernet frame, extracts IP packet.  
2. Checks header validity (version, checksum, TTL).  
3. Decrement TTL. If TTL = 0 → drop & send ICMP Time Exceeded.  
4. Lookup destination in FIB using LPM.  
5. Determine output interface and next-hop IP.  
6. Resolve next-hop MAC via ARP (if needed) and encapsulate in link-layer frame for outgoing interface.  
7. Transmit frame.

### 8.3 Longest Prefix Match (LPM) example
Routing table entries:
- `10.0.0.0/8 → iface1`
- `10.10.0.0/16 → iface2`
- `10.10.5.0/24 → iface3`  
Packet to `10.10.5.20` matches all; choose `/24` because it has the **longest** prefix (most specific).

---

## 9. Routing — Deep dive into algorithms and protocols
Routing determines the paths packets take through networks. Routing protocols compute and exchange reachability info. Major types:

### 9.1 Distance Vector (Bellman-Ford family)
- Each router advertises distance (metric) to each destination to its neighbors.  
- Metric examples: hop-count (RIP), composite metrics (IGRP/EIGRP).  
- Update mechanism: either periodic or triggered by change.  
- Problems: slow convergence and **count-to-infinity**. Mitigations: split horizon, route poisoning, hold-down timers.

**RIP specifics**:
- Metric = hop count, max 15.  
- Periodic updates every 30s.  
- Simple but not scalable.

### 9.2 Link State (Dijkstra family)
- Each router floods link-state advertisements (LSAs) describing directly connected links and costs.  
- All routers build a consistent LSDB (link-state DB) and compute shortest paths with Dijkstra's SPF algorithm.  
- Faster convergence, loop-free paths, supports hierarchical design (areas in OSPF).

**OSPF highlights**
- OSPF areas (backbone area 0), LSA types, link types.  
- Supports route summarization at area borders, authentication, and cost based on link bandwidth (administrative cost).

### 9.3 Hybrid (EIGRP)
- Cisco proprietary; DUAL algorithm  
- Fast convergence, supports unequal-cost load balancing, feasible successors for backup paths.

### 9.4 Path Vector (BGP)
- BGP carries full routing policy info and AS_PATH attribute.  
- Internet routing — policy-based rather than purely metric-based.  
- Route selection involves many attributes (Weight, LocalPref, AS_PATH length, MED, origin, eBGP/iBGP rules, etc.).  
- BGP is slow to converge compared to IGPs but provides policy control necessary on Internet scale.

### 9.5 Route redistribution & administrative distance
- Routers often run multiple routing protocols; **route redistribution** passes routes between protocols but needs careful filtering to avoid loops.  
- **Administrative Distance (AD)** is a router-specific trust metric to choose between routes from different protocols (lower AD preferred). Example: connected (0), static (1), EIGRP (90), OSPF (110), RIP (120), external BGP (20).

---

## 10. Practical CLI commands & tools (Linux / Windows)
- `ip addr show` / `ifconfig` — show IP addresses  
- `ip route show` / `route -n` / `route print` — routing table  
- `arp -a` / `ip neigh` — ARP cache  
- `ping`, `traceroute` / `tracert` — basic diagnostics  
- `tcpdump -i <iface>` / `wireshark` — capture packets and inspect headers  
- `netstat -rn` — routing table  
- `ip rule` / `ip route` for advanced Linux policy routing

---

## 11. Security, Operational Concerns & Best Practices
- **ARP spoofing** → use dynamic ARP inspection, static mappings where appropriate.  
- **ICMP filtering** → rate-limit or restrict types; avoid disabling all ICMP (path MTU and diagnostics depend on it).  
- **BGP security** → RPKI, prefix filtering, peer filtering to prevent route hijacks.  
- **Ingress filtering (BCP38)** → prevent IP spoofing by filtering packets with source addresses not from your network.  
- **Avoid excessive fragmentation** → prefer PMTUD and consistent MTU settings; fragmentation impacts performance and increases attack surface.  
- **Use strong authentication** for routing protocols (MD5/HMAC, TCP-AO for BGP) and control-plane protection features.

---

## 12. Exercises & Worked Problems (Subnetting & Routing)

### Exercise 1 — Subnet calculation
Given network `172.16.0.0/20`, split into subnets that support at least 100 hosts each.  
Solution outline:
- /20 → block size `4096` addresses. Need subnets ≥ 100 hosts ⇒ smallest prefix with ≥ 102 addresses: `/25` → 128 addresses per subnet.  
- Number of /25 subnets in /20 = `2^(25-20) = 2^5 = 32` subnets.  
- First few: `172.16.0.0/25`, `172.16.0.128/25`, `172.16.1.0/25`, ...

### Exercise 2 — Longest Prefix Match
Routing table contains `10.0.0.0/8 → R1`, `10.10.0.0/16 → R2`, `10.10.5.0/24 → R3`. Destination: `10.10.5.200` → choose R3.

### Exercise 3 — Fragmentation arithmetic
Original payload 3500 bytes, header 20, outgoing MTU 1400. Compute fragments and offsets. (Work through same method as section 6.)

---

## 13. Summary — high-level points
- The Network Layer provides end-to-end, inter-network data delivery using logical addressing and routing.  
- IPv4 addressing evolved from classful to CIDR and VLSM for efficient address use.  
- Subnetting and supernetting are inverse operations used to divide or aggregate prefixes.  
- The IPv4 header supports fragmentation; PMTUD helps avoid fragmentation when possible.  
- ARP, ICMP, DHCP, IGMP, and NAT all support IPv4 operations.  
- Forwarding (data-plane) uses LPM; routing (control-plane) uses algorithms like distance-vector, link-state and path-vector.  
- Security and operational best practices are essential to keep the network reliable and safe.

---

## Appendix: Quick Cheatsheet
- Hosts in /n = `2^(32-n) - 2` (typical)  
- Block size = `2^(32 - prefix)`  
- Subnet increment (in last octet) = block size for that octet  
- Default gateways are usually the first or last usable IP (`.1` or `.254`) but can be any usable IP.  
- Useful ports: DNS=53, HTTP=80, HTTPS=443, SSH=22, BGP=179, SNMP=161.

---
*End of guide.*
