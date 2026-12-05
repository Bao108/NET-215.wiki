Welcome to the NET-215 wiki!

Course Journal
* [NET-215](https://github.com/Bao108/NET-215/wiki/NET%E2%80%90215)

---

# 🌐 NET-215 Final 

> **How to use this:** Click any ▶ line to flip a flashcard or reveal an answer. Try to answer *out loud* before you click. If you get one wrong, write the "why" in your own words.

---

## 📋 Table of Contents

1. [Exam Format & Game Plan](#-exam-format--game-plan)
2. [Numbers You MUST Memorize (Cheat Sheet)](#-numbers-you-must-memorize)
3. [Network Protocols, Suites & the OSI Model](#1-network-protocols-suites--the-osi-model)
4. [Ethernet & ARP](#2-ethernet--arp)
5. [VLANs & 802.1Q](#3-vlans--8021q)
6. [Layer 3 — IP, TTL & Routing](#4-layer-3--ip-ttl--routing)
7. [Layer 3 — NAT, Masquerading & PAT](#5-layer-3--nat-masquerading--pat)
8. [Layer 3 — IPv6](#6-layer-3--ipv6)
9. [Subnetting (with the VLSM table)](#7-subnetting)
10. [Layer 4 — Ports, Sockets & UDP](#8-layer-4--ports-sockets--udp)
11. [Layer 4 — TCP](#9-layer-4--tcp)
12. [DHCP](#10-dhcp)
13. [DNS](#11-dns)
14. [HTTP](#12-http)
15. [HTTPS, Cryptography & TLS](#13-https-cryptography--tls)
16. [Wireshark Filter Cheat Sheet](#-wireshark-filter-cheat-sheet)
17. [Packet Tracer Command Cheat Sheet](#-packet-tracer-command-cheat-sheet)
18. [Practice Test — Part 1 (MC, Short Answer, Math)](#-practice-test--part-1)
19. [Practice Test — Part 2 (Scenarios, Captures, Builds)](#-practice-test--part-2)
20. [Night-Before Checklist](#-night-before-checklist)

---

## 🎯 Exam Format & Game Plan

| Part | What's on it | How to prep |
|---|---|---|
| **Part 1** | Multiple choice, short answer, **math on network numbers** (port numbers, header field sizes, HTTP status codes) | Flashcards + the [cheat sheet](#-numbers-you-must-memorize) + the [math drills](#c--math-drills-part-1-style) |
| **Part 2** | Wireshark capture investigation, Packet Tracer builds, "would you use A or B?" scenarios | [Wireshark filters](#-wireshark-filter-cheat-sheet), [Packet Tracer commands](#-packet-tracer-command-cheat-sheet), [scenario drills](#-practice-test--part-2) |

**The one idea that ties the whole course together:**

> Every layer solves **one** problem and adds **one** header to do it. When you look at a packet in Wireshark, you are reading those headers from the outside in: Ethernet (who's next on *this wire*?) → IP (which *network/host* in the world?) → TCP/UDP (which *program* on that host?) → Application (what does the program *want*?).

---

## 🔢 Numbers You MUST Memorize

> Part 1 has math questions built on these. If a number is in this table, assume it can show up in an equation.

### Well-known ports

| Port | Protocol | Transport | Memory hook |
|---|---|---|---|
| 20 / 21 | FTP data / control | TCP | "FTP is old, so it gets the low numbers" |
| 22 | SSH | TCP | "2 2 = secure **2**-way tunnel" |
| 23 | Telnet | TCP | SSH's insecure older sibling, one higher |
| 25 | SMTP | TCP | Sending mail |
| **53** | **DNS** | **UDP** (TCP for zone transfers) | |
| **67** | **DHCP server** | **UDP** | Server = lower number |
| **68** | **DHCP client** | **UDP** | Client = server + 1 |
| **80** | **HTTP** | **TCP** | |
| 110 | POP3 | TCP | |
| 143 | IMAP | TCP | |
| **443** | **HTTPS** | **TCP** | |
| 3389 | RDP | TCP | |

**Port ranges:** 0–1023 well-known · 1024–49151 registered · 49152–65535 dynamic/ephemeral. Ports are **16 bits** → **65,536** values (0–65,535).

### Header sizes

| Header | Size | Notes |
|---|---|---|
| Ethernet header | **14 bytes** | Dest MAC 6 + Src MAC 6 + Type 2 (+ 4-byte CRC/FCS trailer) |
| Ethernet payload | **46–1500 bytes** | 1500 = MTU |
| MAC address | **6 bytes / 48 bits** | First 3 bytes = OUI |
| 802.1Q tag | **4 bytes / 32 bits** | TPID 16 + PCP 3 + DEI 1 + VID 12 |
| ARP message | **28 bytes** (Ethernet/IPv4) | |
| IPv4 header | **20 bytes** min, **60** max | IHL × 4 = header bytes |
| IPv4 address | **32 bits / 4 bytes** | |
| IPv6 header | **40 bytes** fixed | 2× the minimum IPv4 header |
| IPv6 address | **128 bits / 16 bytes** | |
| TCP header | **20 bytes** min, **60** max | Data Offset × 4 = header bytes |
| UDP header | **8 bytes** | 4 fields × 16 bits |
| DNS header | **12 bytes** | ID, Flags, 4 counts — all 16 bits |

### Field widths

| Field | Bits | Max value |
|---|---|---|
| TCP/UDP port | 16 | 65,535 |
| TCP sequence / ack number | 32 | ~4.29 billion |
| TCP window | 16 | 65,535 bytes (without scaling) |
| IPv4 TTL / IPv6 Hop Limit | 8 | 255 |
| VLAN ID | 12 | 4,096 values → **4,094 usable** (0 and 4095 reserved) |
| IPv6 subnet ID (standard) | 16 | 65,536 subnets |
| IPv6 interface ID | 64 | |
| EtherType / TPID | 16 | |

### Magic values

| Value | Meaning |
|---|---|
| `0x0800` | EtherType for IPv4 |
| `0x0806` | EtherType for ARP |
| `0x86DD` | EtherType for IPv6 |
| `0x8100` | 802.1Q TPID (VLAN tag) |
| `FF:FF:FF:FF:FF:FF` | Layer 2 broadcast |
| `255.255.255.255` | Layer 3 (limited) broadcast |
| `0.0.0.0` | "I don't have an IP yet" (DHCP Discover source) |
| IP Protocol **1 / 6 / 17** | ICMP / TCP / UDP |
| TTL **64 / 128** | Common defaults (Linux-ish / Windows) |
| ARP opcode **1 / 2** | Request / Reply |
| DHCP **option 53** | Message type (the only required option) |
| DHCP **T1 = 50%**, **T2 = 87.5%** | Renewal / rebinding timers |

### HTTP status codes

| Range | Meaning | Key codes |
|---|---|---|
| **1xx** | Informational | 100 Continue |
| **2xx** | Success | **200 OK**, 201 Created |
| **3xx** | Redirection | 301 Moved Permanently, 302 Found, **304 Not Modified** |
| **4xx** | **Client** error (you messed up) | **400 Bad Request**, **401 Unauthorized**, **403 Forbidden**, **404 Not Found** |
| **5xx** | **Server** error (it messed up) | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

> 🧠 **401 vs 403:** 401 = "I don't know who you are — log in." 403 = "I know who you are, and the answer is still no."

---

## 1. Network Protocols, Suites & the OSI Model

### 📖 Notes

**Network protocol** = the rules and conventions for communication between network devices. It covers:
- How devices **identify and connect** to each other
- **Formatting** — how data is packaged into messages
- How those messages are **sent and received**

**Protocol suite** = a group of related protocols designed to work together, each handling one piece of the job (e.g., the **TCP/IP suite**: Ethernet, ARP, IP, TCP, UDP, DHCP, DNS, HTTP…).

**Why not one giant protocol?** If one protocol did everything, then changing the medium (wired → wireless), the addressing (IPv4 → IPv6), or running multiple services on one server would mean rewriting *everything*. Modular, layered protocols fix that.

**Benefits of a layered model:**
- Easier protocol design (each layer has a defined job and defined interface above/below)
- Vendors' products interoperate → competition
- Changes in one layer don't break the others
- Gives everyone a common vocabulary

### The OSI Model (7 → 1)

| # | Layer | Job (one line) | PDU name | Examples from this course |
|---|---|---|---|---|
| 7 | **Application** | What the user's program wants | Data | HTTP, DNS, DHCP |
| 6 | **Presentation** | Format, encoding, encryption | Data | TLS (often placed here), compression |
| 5 | **Session** | Start/manage/end conversations | Data | |
| 4 | **Transport** | Which *process*; reliability | **Segment** (TCP) / **Datagram** (UDP) | TCP, UDP |
| 3 | **Network** | Logical addressing & routing across networks | **Packet** | IPv4, IPv6, ICMP |
| 2 | **Data Link** | Delivery on the *local* link (hop to hop) | **Frame** | Ethernet, ARP*, 802.1Q, switches |
| 1 | **Physical** | Bits on the wire/air | **Bits** | Cables, radio |

\*ARP lives between 2 and 3 — it exists to glue them together.

> 🧠 **Mnemonics**
> - 1 → 7: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way
> - 7 → 1: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

### Encapsulation

**Encapsulation** = each layer *prepends* (and sometimes *appends*) its own header to the data from the layer above. The receiver strips them off in reverse order (**de-encapsulation**).

```
Application:                         [ HTTP data ]
Transport:                 [TCP hdr][ HTTP data ]
Network:            [IP hdr][TCP hdr][ HTTP data ]
Data Link: [Eth hdr][IP hdr][TCP hdr][ HTTP data ][FCS]
Physical:  0101100101010010110100101...
```

### 🧠 Why it works this way
- A header is a **note to the matching layer on the other side**. The TCP header is written by your TCP and read only by the server's TCP. Routers in between don't care about it — they only open up to the IP header.
- Every header has a **"what's next?" field** so the receiver knows which protocol to hand the payload to: Ethernet's **Type** → IP's **Protocol** → TCP/UDP's **Port**. That chain is what makes demultiplexing work.

### 🃏 Flashcards

<details>
<summary><b>Define a network protocol.</b></summary>

Rules and conventions for communication between network devices — how they identify/connect, how data is formatted, and how messages are sent and received.
</details>

<details>
<summary><b>Define a protocol suite.</b></summary>

A set of related protocols that work together, each handling one part of communication (e.g., TCP/IP).
</details>

<details>
<summary><b>Name the OSI layers 1 → 7.</b></summary>

Physical, Data Link, Network, Transport, Session, Presentation, Application.
</details>

<details>
<summary><b>What is encapsulation?</b></summary>

Adding (prepending/appending) a layer's header/trailer to the data from the layer above. Each header is removed by the same layer at the destination.
</details>

<details>
<summary><b>PDU names at layers 1, 2, 3, 4?</b></summary>

Bits, Frame, Packet, Segment (TCP) / Datagram (UDP).
</details>

<details>
<summary><b>Why use a layered model instead of one big protocol?</b></summary>

Changes in one layer (e.g., wired → wireless, IPv4 → IPv6) don't force changes in others; vendors interoperate; design is easier; common vocabulary.
</details>

<details>
<summary><b>Which layer do switches work at? Routers?</b></summary>

Switches: Layer 2 (MAC). Routers: Layer 3 (IP).
</details>

### 🎮 Activity: Layer Sort
Put each item at its OSI layer. (Answers below.)

`MAC address` · `Port 443` · `TTL` · `GET /index.html` · `Frame Check Sequence` · `Router` · `Sequence number` · `Cat6 cable` · `VLAN tag` · `DNS A record` · `Hop Limit` · `Switch`

<details>
<summary>▶ Answers</summary>

| Layer | Items |
|---|---|
| 7 | GET /index.html, DNS A record |
| 4 | Port 443, Sequence number |
| 3 | TTL, Router, Hop Limit |
| 2 | MAC address, Frame Check Sequence, VLAN tag, Switch |
| 1 | Cat6 cable |
</details>

---

## 2. Ethernet & ARP

### 📖 Notes — Ethernet Frame

```
+----------+-----------+-----------+--------+-------------------+-------+
| Preamble | Dest MAC  | Src MAC   | Type   | Payload           | CRC   |
| 8 bytes  | 6 bytes   | 6 bytes   | 2 bytes| 46–1500 bytes     | 4 B   |
+----------+-----------+-----------+--------+-------------------+-------+
             \__________ 14-byte header ___/
```

- **Type (EtherType)** — 2 bytes, comes right after the MAC addresses. Says which protocol is inside (`0x0800` IPv4, `0x0806` ARP, `0x86DD` IPv6). This is what lets one computer run multiple protocols at once.
- Wireshark usually doesn't show the preamble or CRC — you'll see a 14-byte Ethernet II header.

### MAC Addresses & OUI

- **48 bits / 6 bytes**, written in hex: `B8-AC-6F-CA-2A-E6` or `b8:ac:6f:ca:2a:e6`
- **First 24 bits (3 bytes) = OUI** (Organizationally Unique Identifier) — assigned to the **vendor** by the **IEEE**. (`B8-AC-6F` = Dell in the slide example.)
- **Last 24 bits = device serial**, assigned by the manufacturer.
- Wireshark shows vendor names like `Dell_ca:2a:e6` because it looks up the OUI.

### Why do we need address resolution?

| | Layer 2 (MAC) | Layer 3 (IP) |
|---|---|---|
| Scope | **Local** — NIC to NIC on the same link | **Global** — across networks |
| Changes per hop? | **Yes** — rewritten at every router | **No** — stays the same end to end (unless NAT) |
| Analogy | "Hand it to the person next to you" | The address on the envelope |

IP sends packets **one hop at a time**. Each hop is a real Layer 2 transmission, which needs the **MAC address of the next hop**. But software only knows the IP. **ARP** turns an IP into a MAC on the local network.

### ARP — Order of Request

```mermaid
flowchart TD
    A[Host has an IP packet to send] --> B{Is destination IP on<br/>MY subnet?<br/>compare using subnet mask}
    B -- Yes --> C[Check ARP cache for DESTINATION's IP]
    B -- No --> D[Check ARP cache for DEFAULT GATEWAY's IP]
    C -- miss --> E[Broadcast ARP Request:<br/>Who has dest IP?]
    D -- miss --> F[Broadcast ARP Request:<br/>Who has gateway IP?]
    E --> G[Unicast ARP Reply with MAC]
    F --> G
    C -- hit --> H[Send frame]
    D -- hit --> H
    G --> I[Save in ARP cache] --> H
```

```mermaid
sequenceDiagram
    participant A as Host A (10.0.0.5)
    participant LAN as Everyone on LAN
    participant B as Host B (10.0.0.9)
    A->>LAN: ARP Request (dst MAC FF:FF:FF:FF:FF:FF)<br/>"Who has 10.0.0.9? Tell 10.0.0.5"
    B->>A: ARP Reply (UNICAST)<br/>"10.0.0.9 is at aa:bb:cc:dd:ee:ff"
    Note over A: Stores binding in ARP cache
```

### ARP Message Format (28 bytes for Ethernet + IPv4)

```
 0               8              16                              31
+---------------+---------------+-------------------------------+
|      Hardware Type (1=Ethernet)|  Protocol Type (0x0800=IPv4) |
+---------------+---------------+-------------------------------+
| HLEN (6)      | PLEN (4)      |  Operation (1=Req, 2=Reply)   |
+---------------+---------------+-------------------------------+
|        Sender Hardware Address (SHA) — 6 bytes                |
|        Sender Protocol Address (SPA) — 4 bytes                |
|        Target Hardware Address (THA) — 6 bytes                |
|        Target Protocol Address (TPA) — 4 bytes                |
+---------------------------------------------------------------+
```

**The four addresses:**
| Field | Meaning | In a Request |
|---|---|---|
| Sender Hardware Address | Sender's MAC | filled in |
| Sender Protocol Address | Sender's IP | filled in |
| Target Hardware Address | Target's MAC | **00:00:00:00:00:00** (unknown — that's the question!) |
| Target Protocol Address | Target's IP | filled in |

Math check: 2 + 2 + 1 + 1 + 2 + 6 + 4 + 6 + 4 = **28 bytes**.

### ARP Caching

- Without caching, **every** datagram would need **3 frames** (request, reply, data). Wasteful bandwidth, broadcasts interrupt every host's CPU, and the sender has to wait.
- So ARP keeps a **small table of bindings** in memory (the ARP cache) and **checks the cache first**.
- Entries **expire** — modern OSes use a random initial timeout of about **15–45 seconds**, extendable to a few minutes if the entry stays in use. The oldest entry is evicted when the table is full.
- View it on Windows: `arp -a`

### ARP & the Default Gateway

If the destination is on another network, you **never ARP for the far host**. You ARP for your **default gateway's IP**, then send the frame to the gateway's MAC with the **far host's IP** in the IP header. That's why in Wireshark a packet to google.com has **dest MAC = your router** but **dest IP = Google**.

### 🔐 Security: MAC Spoofing & ARP Spoofing

| Attack | What it is | Why it works | Defenses |
|---|---|---|---|
| **MAC spoofing** | Changing your NIC's MAC to someone else's | MACs are set in software; switches/filters trust whatever source MAC a frame claims | Port security, 802.1X authentication, don't rely on MAC filtering alone |
| **ARP spoofing / poisoning** | Sending fake ARP replies: "the gateway's IP is at **my** MAC" | ARP has **no authentication** and hosts accept **unsolicited** replies and overwrite their cache | Dynamic ARP Inspection (DAI), static ARP entries for critical hosts, monitoring tools |

ARP spoofing leads to **man-in-the-middle** (attacker relays your traffic while reading it), **denial of service**, or session hijacking.

> In Wireshark, a clue is **one MAC claiming two different IPs** (Wireshark flags "duplicate use of IP address detected") or a flood of unrequested ARP replies.

### 🧠 Why it works this way
- **ARP requests are broadcast** because you *don't know* who has the IP — so you ask everyone. **Replies are unicast** because the target now knows exactly who asked (your MAC is in the Sender Hardware Address field).
- **ARP never crosses a router** because routers don't forward Layer 2 broadcasts. That's why resolution is "local to a network."
- **The MAC changes every hop but the IP doesn't** because the MAC only has to get the frame to the *next* box; the IP has to get the packet to the *final* box.

### 🃏 Flashcards

<details>
<summary><b>How big is a MAC address and what is the OUI?</b></summary>

48 bits (6 bytes). The OUI is the first 24 bits (3 bytes), assigned by the IEEE to identify the vendor. The last 24 bits are the device's unique serial.
</details>

<details>
<summary><b>What does the Ethernet Type field do and how big is it?</b></summary>

2 bytes. Identifies the protocol in the payload (0x0800 IPv4, 0x0806 ARP, 0x86DD IPv6) so a host can run multiple protocols at once.
</details>

<details>
<summary><b>Ethernet header size? Payload range?</b></summary>

14 bytes (6 + 6 + 2). Payload 46–1500 bytes. Plus 4-byte CRC trailer.
</details>

<details>
<summary><b>Why do we need both MAC and IP addresses?</b></summary>

MAC = local hop-to-hop delivery on one link. IP = end-to-end delivery across networks. Every IP hop still needs a real Layer 2 transmission, so we need the next hop's MAC.
</details>

<details>
<summary><b>What is the destination MAC of an ARP request? Of a reply?</b></summary>

Request: FF:FF:FF:FF:FF:FF (broadcast). Reply: unicast to the requester's MAC.
</details>

<details>
<summary><b>What's in the Target Hardware Address of an ARP request?</b></summary>

All zeros (00:00:00:00:00:00) — it's the unknown being asked for.
</details>

<details>
<summary><b>A host wants to reach 8.8.8.8. Whose MAC does it ARP for?</b></summary>

Its default gateway's — because 8.8.8.8 is not on the local subnet.
</details>

<details>
<summary><b>How many frames per datagram without ARP caching?</b></summary>

3 — ARP request, ARP reply, and the data frame itself.
</details>

<details>
<summary><b>Windows command to view the ARP cache?</b></summary>

`arp -a`
</details>

<details>
<summary><b>Typical ARP cache timeout?</b></summary>

Random initial 15–45 seconds; can extend to a few minutes with continued use.
</details>

<details>
<summary><b>Why is ARP spoofing possible?</b></summary>

ARP has no authentication and hosts accept unsolicited replies, overwriting their cache with whatever MAC the attacker claims.
</details>

<details>
<summary><b>ARP opcodes?</b></summary>

1 = Request, 2 = Reply.
</details>

### 🎮 Activity: Follow the Frame
PC1 `192.168.1.10/24` (MAC `AA`) sends a ping to Server `10.5.5.5` (MAC `DD`). Router R1 has `192.168.1.1` (MAC `BB`) on the LAN side and `172.16.0.1` (MAC `CC`) on the WAN side. R2 is `172.16.0.2` (MAC `EE`) and is directly connected to the server's network.

Fill in the blanks for each hop:

| Hop | Src MAC | Dst MAC | Src IP | Dst IP |
|---|---|---|---|---|
| PC1 → R1 | ? | ? | ? | ? |
| R1 → R2 | ? | ? | ? | ? |
| R2 → Server | ? | ? | ? | ? |

<details>
<summary>▶ Answer</summary>

| Hop | Src MAC | Dst MAC | Src IP | Dst IP |
|---|---|---|---|---|
| PC1 → R1 | AA | BB | 192.168.1.10 | 10.5.5.5 |
| R1 → R2 | CC | EE | 192.168.1.10 | 10.5.5.5 |
| R2 → Server | R2's LAN MAC | DD | 192.168.1.10 | 10.5.5.5 |

**The lesson:** MACs are rewritten at every hop; IPs never change (no NAT here). PC1 ARPs for **192.168.1.1**, not 10.5.5.5.
</details>

---

## 3. VLANs & 802.1Q

### 📖 Notes

**VLAN (Virtual LAN)** = a group of devices on one or more LANs configured to communicate **as if they were on the same wire**, even though they're on different physical segments. Based on **logical**, not physical, connections → very flexible.

**Purpose:**
- **Each VLAN is its own broadcast domain** → smaller broadcast domains, less ARP/DHCP noise
- **Separation/security** — Marketing PCs and Accounting PCs can sit side-by-side but be on different networks
- **Flexibility** — move people without rewiring

### VLANs = how you implement subnetting (VLSM) physically
- Usually **1 VLAN = 1 IP subnet**.
- After you design your subnets on paper, VLANs let you put them on the same physical switches.
- **Traffic between VLANs must be routed** — through a router (e.g., "router-on-a-stick") or a Layer 3 switch. A switch alone cannot pass traffic between VLANs.

### Access vs. Trunk Ports

| | **Access port** | **Trunk port** |
|---|---|---|
| Connects to | End devices (PCs, printers, phones) | Other switches / routers |
| VLANs carried | **Exactly one** | **Many** |
| Tagging | Frames **untagged** | Frames **tagged** with 802.1Q (except the **native VLAN**, which is untagged) |

**Native VLAN** = the default VLAN for untagged frames on a trunk. Admin can change it. Must match on both ends.

VLAN IDs must be **consistent across switches** (VLAN 20 = Marketing everywhere).

### 802.1Q ("dot1q") Tag

Inserted **between the Source MAC and the EtherType** when a frame crosses a trunk:

```
| Dest MAC (6) | Src MAC (6) | 802.1Q Tag (4) | Type (2) | Payload | FCS (4) |
                               |
         +---------------------+----------------------------------+
         | TPID 16 bits = 0x8100 | PCP 3 | DEI 1 | VLAN ID 12 bits |
         +---------------------------------------------------------+
                                  \_______ TCI (16 bits) _______/
```

| Field | Bits | Purpose |
|---|---|---|
| **TPID** (Tag Protocol ID) | 16 | `0x8100` = "this frame is 802.1Q-tagged" (sits where EtherType normally is) |
| **PCP** (Priority Code Point) | 3 | Class of service (802.1p priority) |
| **DEI** (Drop Eligible Indicator) | 1 | Can be dropped under congestion |
| **VID** (VLAN ID) | **12** | Which VLAN. 2¹² = 4096; `0x000` and `0xFFF` reserved → **4,094 usable** |

(Many switches support far fewer at once — the slides mention ~255.)

### 🧠 Why it works this way
- **Why tag only on trunks?** An access port only carries one VLAN, so the switch already knows which VLAN the frame belongs to. A trunk carries many VLANs over one cable, so the receiving switch needs a label to know where each frame goes.
- **Why must inter-VLAN traffic be routed?** Different VLAN = different broadcast domain = different subnet. Getting between subnets is literally the definition of a router's job.
- **Why does TPID = 0x8100 work?** It sits exactly where the EtherType normally is. A device reading the frame sees "8100" and knows: "4 more bytes of tag, *then* the real EtherType."

### 🃏 Flashcards

<details>
<summary><b>Define a VLAN.</b></summary>

A logical group of devices that communicate as if on the same wire, even if on different physical LAN segments. Each VLAN is its own broadcast domain.
</details>

<details>
<summary><b>How do VLANs relate to subnetting?</b></summary>

VLANs are the physical implementation of a subnetting (VLSM) plan — typically one VLAN per subnet, letting different subnets share the same switches.
</details>

<details>
<summary><b>Access port vs trunk port?</b></summary>

Access: one VLAN, connects end devices, untagged. Trunk: multiple VLANs, connects switches/routers, frames tagged with 802.1Q.
</details>

<details>
<summary><b>What is the purpose of the 802.1Q header?</b></summary>

To tag frames crossing a trunk with their VLAN ID so the receiving switch knows which VLAN each frame belongs to.
</details>

<details>
<summary><b>Size of the 802.1Q tag and its VLAN ID field?</b></summary>

4 bytes (32 bits) total; VLAN ID is 12 bits.
</details>

<details>
<summary><b>TPID value for 802.1Q?</b></summary>

0x8100
</details>

<details>
<summary><b>How many usable VLAN IDs and why?</b></summary>

4,094. 12 bits = 4,096 values, minus reserved 0x000 and 0xFFF.
</details>

<details>
<summary><b>What is the native VLAN?</b></summary>

The VLAN assigned to untagged frames on a trunk — a default VLAN set by the admin.
</details>

<details>
<summary><b>Can two PCs in different VLANs on the same switch talk directly?</b></summary>

No. They're in different broadcast domains/subnets; traffic must go through a router or Layer 3 switch.
</details>

### 🎮 Activity: Port Planner
Two switches (SW1, SW2) are connected by `Gi0/1`. Engineering (VLAN 10) and Marketing (VLAN 20) have PCs on both switches. A router connects to SW1 `Gi0/2` to route between them.

Label each port as **access (which VLAN)** or **trunk**:
1. SW1 Fa0/1 → Engineering PC
2. SW1 Fa0/2 → Marketing PC
3. SW1 Gi0/1 → SW2
4. SW1 Gi0/2 → Router
5. SW2 Fa0/5 → Marketing PC

<details>
<summary>▶ Answers</summary>

1. Access, VLAN 10
2. Access, VLAN 20
3. **Trunk** (carries 10 and 20 between switches)
4. **Trunk** (router-on-a-stick: router uses subinterfaces `g0/0.10` and `g0/0.20` with `encapsulation dot1Q`)
5. Access, VLAN 20
</details>

---

## 4. Layer 3 — IP, TTL & Routing

### 📖 Notes — IP's Important Functions

1. **Addressing** — identifies both the **network** (Net ID) and the **host** (Host ID) of an interface.
2. **Routing / indirect delivery** — the destination is often on a distant network, so NIC-to-NIC (Layer 2) won't reach it. **Routers** forward the packet using IP addresses.
3. **Fragmentation & reassembly** — Layers 1/2 have a max frame size (MTU). IP can split datagrams into fragments; the **receiving host** reassembles them.

### IPv4 Header (20 bytes minimum)

```
 0       4       8              16      19                     31
+-------+-------+---------------+-------------------------------+
|Version|  IHL  | DSCP/ToS      |        Total Length           |
+-------+-------+---------------+------+------------------------+
|        Identification         |Flags |   Fragment Offset      |
+---------------+---------------+------+------------------------+
| Time To Live  |   Protocol    |       Header Checksum         |
+---------------+---------------+-------------------------------+
|                    Source IP Address (32)                     |
+---------------------------------------------------------------+
|                 Destination IP Address (32)                   |
+---------------------------------------------------------------+
|                    Options (if IHL > 5)                       |
+---------------------------------------------------------------+
```

| Field | Bits | Key fact |
|---|---|---|
| Version | 4 | `4` for IPv4 |
| **IHL (Header Length)** | 4 | Counted in 32-bit words → **multiply by 4** for bytes. `5` → 20 bytes. Max `15` → 60 bytes |
| DSCP / ToS | 8 | Quality of service |
| Total Length | 16 | Header + data, in bytes. Max 65,535 |
| Identification, Flags, Fragment Offset | 16 / 3 / 13 | Fragmentation & reassembly |
| **TTL** | 8 | Hop counter (max 255) |
| **Protocol** | 8 | What's inside: **1 ICMP, 6 TCP, 17 UDP** |
| Header Checksum | 16 | Error check on header only |
| Source / Dest IP | 32 each | |

### Time-To-Live (TTL)

- Set when the datagram is created (max **255**; common defaults **64** or **128**).
- **Decremented by 1 at each router.**
- If it hits **0**, the router **discards** it and may send an **ICMP Time Exceeded** message back to the sender.
- Purpose: **prevent packets from looping forever** when routing is misconfigured.
- Bonus: `traceroute`/`tracert` works by sending packets with TTL 1, 2, 3… and listening for those ICMP Time Exceeded messages.

### Routing Principles

- **Routers move packets between different networks** using the **Net ID** of the destination IP.
- Without routers = one giant broadcast domain (one "zip code" for everyone) → ARP and other broadcasts hit every system.
- **Switching (L2)** — tracks MAC address ↔ port; forwards on MAC.
- **Routing (L3)** — tracks Network ID ↔ next-hop router; forwards on destination network. **A router only needs to know the next hop, not the whole path.**

### Routing Tables

Minimum columns:

| Column | Meaning |
|---|---|
| **Network address** | The destination network |
| **Subnet mask** | How many bits are the Net ID |
| **Next hop** | IP of the neighbor router to send it to (or "directly connected") |
| **Interface** | Which of the router's own ports to send it out of |

May also include **metric/distance** and **preference** (administrative distance).

Example from the deck:

| Network | Mask | Next Hop | Interface |
|---|---|---|---|
| 153.104.0.0 | 255.255.0.0 | 192.168.10.1 | 2 |
| 129.170.0.0 | 255.255.0.0 | 192.168.10.1 | 2 |
| 192.168.10.0 | 255.255.255.0 | Direct | Connected |
| 216.87.23.0 | 255.255.255.0 | 192.168.2.2 | 3 |

**Lookup rule:** if more than one entry matches, the **most specific (longest prefix)** wins. A **default route** `0.0.0.0/0` catches anything else.

### How tables get built

| | Static | Dynamic |
|---|---|---|
| How | Admin types it: `ip route 192.168.4.0 255.255.255.0 192.168.3.2` | Routers share routes using a **routing protocol** |
| Pros | Simple, predictable, no overhead | Scales; adapts automatically when links fail |
| Cons | **Doesn't scale** (hundreds of networks × dozens of routers); no automatic failover | Overhead, more complex |

### Distance Vector vs. Link State

| | **Distance Vector** (e.g., **RIPv2**) | **Link State** (e.g., **OSPF**) |
|---|---|---|
| What gets shared | **Entire routing table**, to neighbors | **Link State Advertisements (LSAs)** about links — flooded to all routers |
| When | **Periodically** (every 30–60 s) whether anything changed or not | Initial sync, then **only when something changes**; Hellos every **10 s** as keep-alives |
| Metric | **Hop count only** | **Cost based on bandwidth** |
| View of network | "Routing by rumor" — only knows what neighbors say | Every router builds a **full map** and computes shortest paths |
| Pros | Very easy to configure; fine for small/simple networks | Fast convergence, scalable, smarter path choice |
| Cons | **Noisy** (lots of broadcasts), **slow to converge**, doesn't scale; RIP max 15 hops | More complex, more CPU/memory |

> OSPF = **Open Shortest Path First**, the most popular interior gateway protocol (IGP).

### 🧠 Why it works this way
- **TTL is a safety valve.** Routing loops happen; without TTL a looping packet would bounce forever and pile up until links melted. TTL guarantees every packet eventually dies.
- **Routers only know the next hop** for the same reason the post office in Vermont doesn't know which mail carrier delivers on your street in Texas — it just needs to know which truck to put it on next. That's what makes the Internet scale.
- **RIP picks bad paths sometimes**: a 2-hop path over slow links beats a 3-hop path over gigabit links, because hops are the only thing RIP counts. OSPF uses bandwidth, so it'd pick the fast path.
- **IHL × 4** because the field is only 4 bits (max 15). Counting in 4-byte words lets 4 bits describe up to 60 bytes.

### 🃏 Flashcards

<details>
<summary><b>Three important functions of IP?</b></summary>

Addressing, routing (indirect delivery), fragmentation & reassembly.
</details>

<details>
<summary><b>IHL = 5. Header length in bytes?</b></summary>

5 × 4 = 20 bytes.
</details>

<details>
<summary><b>What does TTL do, and what happens at 0?</b></summary>

Limits hops to prevent infinite loops. Each router subtracts 1; at 0 the router discards the packet and may send ICMP Time Exceeded to the sender.
</details>

<details>
<summary><b>Max TTL? Common defaults?</b></summary>

255. Defaults usually 64 or 128.
</details>

<details>
<summary><b>IP Protocol field values for ICMP, TCP, UDP?</b></summary>

1, 6, 17.
</details>

<details>
<summary><b>Four minimum fields of a routing table?</b></summary>

Network address, subnet mask, next hop, interface.
</details>

<details>
<summary><b>Switching vs routing — what does each look at?</b></summary>

Switching: Layer 2 MAC addresses → port. Routing: Layer 3 destination Network ID → next hop.
</details>

<details>
<summary><b>Why do we need routing protocols?</b></summary>

Static routes don't scale to hundreds of networks/dozens of routers and don't adapt to failures. Routing protocols let routers share and update routes automatically.
</details>

<details>
<summary><b>Distance vector vs link state in one sentence each?</b></summary>

DV (RIP): periodically sends its whole table to neighbors; metric = hop count. LS (OSPF): sends Hellos + LSAs only on changes; each router builds a full map; metric based on bandwidth.
</details>

<details>
<summary><b>RIPv2 update interval? OSPF hello interval?</b></summary>

RIP: every ~30 (–60) seconds. OSPF Hello: every 10 seconds (default).
</details>

<details>
<summary><b>Why is RIP called "noisy" and "slow to converge"?</b></summary>

It broadcasts/multicasts its full table every 30 s even if nothing changed, and changes spread one neighbor at a time per update cycle.
</details>

### 🎮 Activity: Be the Router
Router table:

| Network | Mask | Next Hop | Interface |
|---|---|---|---|
| 10.0.0.0 | /8 | 192.168.1.2 | G0/1 |
| 10.20.0.0 | /16 | 192.168.2.2 | G0/2 |
| 172.16.5.0 | /24 | Direct | G0/0 |
| 0.0.0.0 | /0 | 203.0.113.1 | G0/3 |

Where does each packet go?
1. Dest `10.20.4.7`
2. Dest `10.99.1.1`
3. Dest `172.16.5.88`
4. Dest `8.8.8.8`
5. A packet arrives with TTL = 1. What happens?

<details>
<summary>▶ Answers</summary>

1. **192.168.2.2 via G0/2** — matches both /8 and /16; **longest prefix (/16) wins**.
2. **192.168.1.2 via G0/1** — only the /8 matches.
3. **Directly out G0/0** (router ARPs for 172.16.5.88 itself).
4. **203.0.113.1 via G0/3** — default route.
5. Router decrements to 0, **drops it**, and sends **ICMP Time Exceeded** to the source.
</details>

---

## 5. Layer 3 — NAT, Masquerading & PAT

### 📖 Notes

**NAT (Network Address Translation)** = remapping one IP address space into another by **modifying IP header address information while the packet is in transit** through a routing device.

**Why NAT exists:** Public IPv4 addresses are scarce. In the Medical Center scenario, the ISP gave `210.84.27.0/24` = **254 public IPs** — enough for a few dozen servers, but not thousands of clients. Since **clients make outbound connections**, they can **share** public IPs.

### Functions of a NAT'ing router
1. **Rewrite the Layer 3 header** — swap the private **source IP** for a public one on the way out.
2. **Keep a translation table** — remember who sent what, so **return traffic** gets translated back and delivered to the right internal client.

(Just like every router rewrites the Layer 2 header at every hop, a NAT router *also* rewrites the Layer 3 header.)

### IP Masquerading
- The **private source IP** is replaced with the router's **public IP** on outgoing packets → private networks are "hidden" behind it.
- Communication works **only when the conversation starts from inside**. An inside client can browse an outside website, but an outside client **can't** browse a website hosted inside.
- The router keeps **stateful translation tables** per conversation.
- Common on client networks (labs, homes, Wi-Fi).

### PAT (Port Address Translation) — "NAT overload"
- The most common implementation of masquerading: **many inside hosts → one public IP**.
- **Primary goal: conserve IP addresses.** Masquerading/hiding is secondary.
- Tracks sessions using the **source port** (Layer 4!). If two inside hosts pick the same source port, the PAT router changes one of them.

**PAT translation table example:**

| Inside (private) socket | Outside (public) socket | Destination |
|---|---|---|
| 192.168.1.10:**51000** | 210.84.27.1:**51000** | 93.184.216.34:443 |
| 192.168.1.22:**51000** | 210.84.27.1:**51001** | 93.184.216.34:443 |
| 192.168.1.35:**49200** | 210.84.27.1:**49200** | 8.8.8.8:53 |

```mermaid
sequenceDiagram
    participant PC as PC 192.168.1.10:51000
    participant R as PAT Router (public 210.84.27.1)
    participant S as Web Server 93.184.216.34:443
    PC->>R: src 192.168.1.10:51000 → dst 93.184.216.34:443
    Note over R: Rewrite src → 210.84.27.1:51000<br/>Save mapping in table
    R->>S: src 210.84.27.1:51000 → dst 93.184.216.34:443
    S->>R: src 93.184.216.34:443 → dst 210.84.27.1:51000
    Note over R: Look up 51000 → 192.168.1.10
    R->>PC: src 93.184.216.34:443 → dst 192.168.1.10:51000
```

### 🧠 Why it works this way
- **Why can't outsiders start a connection in?** The translation table entry only exists *after* an inside host sends something out. An unsolicited packet arriving at the public IP has no matching entry, so the router has no idea which inside host it's for. (Servers need a **static NAT/port forward** or a real public IP.)
- **Why ports?** The public IP is shared, so the IP alone can't tell the router which inside host a reply belongs to. The port number in the reply is unique per session → it becomes the lookup key.

### 🃏 Flashcards

<details>
<summary><b>Purpose of NAT?</b></summary>

Remap private IP address space to public addresses (conserve scarce public IPv4 addresses and hide internal networks).
</details>

<details>
<summary><b>Two functions of a NAT'ing router?</b></summary>

Rewrite the source IP in the Layer 3 header, and maintain a translation table so replies are sent back to the correct internal host.
</details>

<details>
<summary><b>What is IP masquerading?</b></summary>

NAT where private source IPs are replaced with a public IP; only allows conversations that originate from inside.
</details>

<details>
<summary><b>What is PAT and what does it track?</b></summary>

Port Address Translation — many hosts share one public IP; sessions are tracked by source port number.
</details>

<details>
<summary><b>Primary goal of PAT?</b></summary>

Conserve public IP addresses (masquerading is secondary).
</details>

<details>
<summary><b>Can an Internet client reach a web server on a masqueraded network?</b></summary>

No — masquerading only supports conversations initiated from inside. You'd need static NAT/port forwarding.
</details>

<details>
<summary><b>NAT rewrites which header? A normal router rewrites which header at every hop?</b></summary>

NAT rewrites the Layer 3 (IP) header (and Layer 4 ports for PAT). Every router rewrites the Layer 2 (Ethernet) header.
</details>

---

## 6. Layer 3 — IPv6

### 📖 Notes

**Same as IPv4:** connectionless; has a hop limit (like TTL).
**Different:** basically every detail.

| | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | **128 bits** |
| Notation | Dotted decimal | **Colon hex** |
| Header | 20–60 bytes, variable | **40 bytes, fixed** |
| # header fields | More (12+) | **Fewer (8)** |
| Options | In the header | **Extension headers** (via Next Header) |
| Header checksum | Yes | **No** (left to L2/L4) |
| Fragmentation | Routers can fragment | **Only the source** (extension header) |
| Broadcast | Yes | **No broadcasts** — uses multicast |
| Address resolution | ARP | **Neighbor Discovery (ICMPv6)** |
| TTL | TTL | **Hop Limit** |

### Address format

- **128 bits** = 8 groups × 16 bits. Each group = **4 hex digits** (2 bytes), separated by colons.
- **Rule 1 — drop leading zeros** in any group: `0db8` → `db8`, `0003` → `3`, `0000` → `0`
- **Rule 2 — zero compression:** replace **one** run of consecutive all-zero groups with `::`. **Only once per address** (otherwise you can't tell how many zeros each `::` stands for).
- If two zero-runs tie, compress the **first**; if they differ, compress the **longest**.

```
Full:        2001:0db8:0000:0000:0000:ff00:0042:8329
Drop zeros:  2001:db8:0:0:0:ff00:42:8329
Compress:    2001:db8::ff00:42:8329
```

### Standard structure & subnetting

```
|<---- 48 bits ---->|<- 16 ->|<----------- 64 bits ----------->|
|  Routing Prefix   |Subnet ID|        Interface ID            |
|  (from ISP/RIR)   |(you!)   |        (host)                  |
|<------- 64-bit network prefix ---->|
```

- **/48** routing prefix assigned to the organization (Champlain: `2620:E4:C000::/48`)
- **16-bit Subnet ID** → **2¹⁶ = 65,536 subnets** (like having a whole IPv4 Class B's worth of subnets)
- **64-bit Interface ID** — always use /64 for host subnets because **auto-configuration (SLAAC) needs 64 bits**
- Champlain subnets: `2620:E4:C000:1::/64`, `2620:E4:C000:2::/64` … `2620:E4:C000:FFFF::/64`
- Masks are written in **CIDR only** (`/64`), not like `ffff:ffff:...`

### IPv6 Base Header (40 bytes)

```
 0      4              12                                     31
+------+---------------+--------------------------------------+
|Ver(6)| Traffic Class |           Flow Label (20 bits)       |
+------+---------------+-------------+------------+-----------+
|      Payload Length (16)           | Next Header| Hop Limit |
+------------------------------------+------------+-----------+
|               Source Address (128 bits)                     |
+-------------------------------------------------------------+
|             Destination Address (128 bits)                  |
+-------------------------------------------------------------+
```

| Field | IPv4 equivalent | Purpose |
|---|---|---|
| Version | Version | `6` |
| **Traffic Class** | ToS/DSCP | Differentiated services (low latency for keystrokes, low jitter for audio) |
| **Flow Label** | *(new)* | Associates datagrams with a particular flow/path |
| **Payload Length** | Total Length | Length of what follows the base header |
| **Next Header** | Protocol | Type of the next extension header **or** the upper protocol (TCP, UDP, ICMPv6) |
| **Hop Limit** | TTL | Decremented per router |

**Removed:** Header Length (fixed size now), Header Checksum, Identification/Flags/Fragment Offset (moved to an extension header), Options (moved to extension headers).

### Other differences
- **No Layer 3 broadcast** → affects protocols like DHCP that relied on broadcast.
- **No ARP** → **Neighbor Discovery** + **Router Solicitation/Advertisement**, all via **ICMPv6**, using **link-local addresses** (`fe80::/10`).
- **ICMPv6 is critical** — block it and IPv6 breaks.

### 🧠 Why it works this way
- **Fixed 40-byte header = faster routers.** Like an automated mail sorter that only handles one envelope size. No length to parse, no checksum to recompute at every hop (TTL changes would force a recompute in IPv4).
- **Why `::` only once?** `2001::1::5` — is it 2001:0:0:1:0:5? 2001:0:1:0:0:5? You can't tell. One `::` is unambiguous because you know the total must be 8 groups.
- **Why 128 bits?** 2³² ≈ 4.3 billion addresses ran out. 2¹²⁸ is enough for decades of growth, which also removes much of the need for NAT.

### 🃏 Flashcards

<details>
<summary><b>IPv6 address size, and how many bits per group?</b></summary>

128 bits; 8 groups of 16 bits (4 hex digits each).
</details>

<details>
<summary><b>Two rules for shortening IPv6 addresses?</b></summary>

1) Omit leading zeros in each group. 2) Replace one run of consecutive zero groups with `::` — only once per address.
</details>

<details>
<summary><b>Why can `::` only appear once?</b></summary>

With two, you couldn't tell how many zero groups each one represents — the address would be ambiguous.
</details>

<details>
<summary><b>Standard IPv6 split?</b></summary>

48-bit routing prefix + 16-bit subnet ID + 64-bit interface ID.
</details>

<details>
<summary><b>How many subnets does a /48 give with a 16-bit subnet ID?</b></summary>

2¹⁶ = 65,536.
</details>

<details>
<summary><b>Why should hosts always get a /64?</b></summary>

Auto-configuration (SLAAC) requires a 64-bit interface ID.
</details>

<details>
<summary><b>IPv6 header size?</b></summary>

40 bytes, fixed.
</details>

<details>
<summary><b>IPv6 field that replaces TTL? That replaces Protocol?</b></summary>

Hop Limit; Next Header.
</details>

<details>
<summary><b>What does Next Header do?</b></summary>

Identifies the next extension header, or if none, the upper-layer protocol (TCP, UDP, ICMPv6).
</details>

<details>
<summary><b>What replaces ARP in IPv6?</b></summary>

Neighbor Discovery using ICMPv6.
</details>

<details>
<summary><b>Name 3 IPv4 header fields removed in IPv6.</b></summary>

Header length, header checksum, fragmentation fields (ID/flags/offset), options.
</details>

<details>
<summary><b>Does IPv6 use broadcast?</b></summary>

No — it uses multicast.
</details>

### 🎮 Activity: Compress / Expand

Compress these:
1. `2001:0db8:0000:0000:0000:ff00:0042:8329`
2. `fe80:0000:0000:0000:0202:b3ff:fe1e:8329`
3. `2001:0db8:0000:0001:0000:0000:0000:0001`
4. `2001:0db8:0000:0000:1111:0000:0000:2222` (tricky — tie!)

Expand these to full form:

5. `2620:e4:c000:5::1`
6. `ff02::1`

Valid or invalid?

7. `2001::1::5`
8. `2001:db8::g1`

<details>
<summary>▶ Answers</summary>

1. `2001:db8::ff00:42:8329`
2. `fe80::202:b3ff:fe1e:8329`
3. `2001:db8:0:1::1` — compress the **longer** run (the 3 zeros at the end), not the single `0`
4. `2001:db8::1111:0:0:2222` — two runs of equal length → compress the **first**
5. `2620:00e4:c000:0005:0000:0000:0000:0001`
6. `ff02:0000:0000:0000:0000:0000:0000:0001` (the all-nodes multicast address)
7. **Invalid** — two `::`
8. **Invalid** — `g` is not a hex digit (0–9, a–f only)

**Bonus:** In `2620:e4:c000:5::1/64`, what is the subnet ID? → `5` (the 4th group). The interface ID is `::1`.
</details>

---

## 7. Subnetting

> **The VLSM table will be provided on the exam. Your job is to know how to USE it.** Here it is — practice with exactly this.

### The VLSM Table

| Mask | CIDR | Host bits | # IPs (2ⁿ) | Usable hosts (2ⁿ − 2) | Block size / "magic number" |
|---|---|---|---|---|---|
| 255.255.240.0 | /20 | 12 | 4096 | 4094 | 16 (3rd octet) |
| 255.255.248.0 | /21 | 11 | 2048 | 2046 | 8 (3rd octet) |
| 255.255.252.0 | /22 | 10 | 1024 | 1022 | 4 (3rd octet) |
| 255.255.254.0 | /23 | 9 | 512 | 510 | 2 (3rd octet) |
| 255.255.255.0 | /24 | 8 | 256 | 254 | 1 (3rd octet) |
| 255.255.255.128 | /25 | 7 | 128 | 126 | 128 |
| 255.255.255.192 | /26 | 6 | 64 | 62 | 64 |
| 255.255.255.224 | /27 | 5 | 32 | 30 | 32 |
| 255.255.255.240 | /28 | 4 | 16 | 14 | 16 |
| 255.255.255.248 | /29 | 3 | 8 | 6 | 8 |
| 255.255.255.252 | /30 | 2 | 4 | 2 | 4 |

**Mask-octet values:** `128 192 224 240 248 252 254 255` = 1–8 network bits in that octet.

### The Rules
- **All 0s in the host ID = the network address** (can't assign to a host)
- **All 1s in the host ID = the broadcast address** (can't assign to a host)
- That's why usable = **2ⁿ − 2**
- **CIDR** `/26` = number of 1-bits in the mask = `255.255.255.192`

### 🛠 The 4-Step Method (works every time)

Example: **192.168.10.77/26**

1. **Block size** = 256 − interesting mask octet = 256 − 192 = **64** (or read it from the table: /26 → 64 IPs)
2. **Find the multiple of the block size at or below** the address's octet: 0, 64, 128, 192 → 77 is in the **64** block → **network = 192.168.10.64**
3. **Broadcast** = next block − 1 = 128 − 1 → **192.168.10.127**
4. **Usable range** = network + 1 through broadcast − 1 → **192.168.10.65 – 192.168.10.126** (62 hosts)

For **/17–/23**, the "interesting" octet is the **3rd**: e.g. 172.16.45.200/20 → block 16 in the 3rd octet → 45 falls in 32–47 → network **172.16.32.0**, broadcast **172.16.47.255**.

### Champlain example (from the deck)
- Champlain got **216.93.144.0/20** → 12 host bits → 4,094 usable.
- Re-subnetted to **/24** → takes 4 more bits for network → 2⁴ = **16 subnets**: `216.93.144.0/24` through `216.93.159.0/24`.

### 🧠 Why it works this way
- The mask is literally a bit-mask: 1s mark the network part, 0s mark the host part. AND the IP with the mask and you get the network address.
- **Block size = 2^(host bits in that octet)** — that's why subnets always start on multiples of the block size.
- **Subnetting exists because big broadcast domains are bad.** Borrowing host bits makes more, smaller networks.

### 🃏 Flashcards

<details>
<summary><b>/27 in dotted decimal? Usable hosts?</b></summary>

255.255.255.224; 30 usable.
</details>

<details>
<summary><b>255.255.252.0 in CIDR?</b></summary>

/22
</details>

<details>
<summary><b>Smallest subnet for 500 hosts?</b></summary>

/23 (510 usable). /24 only gives 254.
</details>

<details>
<summary><b>Smallest subnet for a point-to-point router link?</b></summary>

/30 — exactly 2 usable.
</details>

<details>
<summary><b>What is the host ID of the network address? Broadcast address?</b></summary>

Network: all 0s. Broadcast: all 1s.
</details>

<details>
<summary><b>Why is usable = total − 2?</b></summary>

The all-0s (network) and all-1s (broadcast) addresses can't be assigned to hosts.
</details>

<details>
<summary><b>How many /24s fit in a /20?</b></summary>

2⁴ = 16.
</details>

<details>
<summary><b>What is /19 in dotted decimal?</b></summary>

255.255.224.0
</details>

### 🎮 Activity: Subnet Speed Drill
For each, find **network, broadcast, first usable, last usable, # usable**.

1. `192.168.10.77/26`
2. `172.16.45.200/20`
3. `10.1.1.130/30`
4. `216.93.150.10/22`
5. `192.168.50.200/28`
6. `172.20.99.99/19`
7. Can you assign `192.168.1.63/26` to a host?
8. Are `10.0.5.10/21` and `10.0.3.200/21` on the same subnet?

<details>
<summary>▶ Answers</summary>

| # | Network | Broadcast | First | Last | Usable |
|---|---|---|---|---|---|
| 1 | 192.168.10.64 | 192.168.10.127 | .65 | .126 | 62 |
| 2 | 172.16.32.0 | 172.16.47.255 | 172.16.32.1 | 172.16.47.254 | 4094 |
| 3 | 10.1.1.128 | 10.1.1.131 | .129 | .130 | 2 |
| 4 | 216.93.148.0 | 216.93.151.255 | 216.93.148.1 | 216.93.151.254 | 1022 |
| 5 | 192.168.50.192 | 192.168.50.207 | .193 | .206 | 14 |
| 6 | 172.20.96.0 | 172.20.127.255 | 172.20.96.1 | 172.20.127.254 | 8190 |

7. **No** — it's the **broadcast** of 192.168.1.0/26 (block 64: 0–63).
8. **Yes** — /21 = block 8 in the 3rd octet; both 5 and 3 fall in 0–7 → both are in **10.0.0.0/21**.
</details>

### 🎮 Activity: VLSM Design (Part 2 style)
You have **216.93.144.0/24**. Design subnets for:
- Engineering: 100 hosts
- Marketing: 50 hosts
- Accounting: 25 hosts
- Two router-to-router links

**Tip:** Always allocate **biggest first**, so blocks line up.

<details>
<summary>▶ Answer</summary>

| Subnet | Need | Prefix | Network | Usable range | Broadcast |
|---|---|---|---|---|---|
| Engineering | 100 | /25 (126) | 216.93.144.0 | .1 – .126 | .127 |
| Marketing | 50 | /26 (62) | 216.93.144.128 | .129 – .190 | .191 |
| Accounting | 25 | /27 (30) | 216.93.144.192 | .193 – .222 | .223 |
| Link 1 | 2 | /30 (2) | 216.93.144.224 | .225 – .226 | .227 |
| Link 2 | 2 | /30 (2) | 216.93.144.228 | .229 – .230 | .231 |

Leftover: 216.93.144.232 – .255 for growth. In Packet Tracer, each department would be its own **VLAN**, with the router's subinterface taking the **first usable** IP as the default gateway.
</details>

---

## 8. Layer 4 — Ports, Sockets & UDP

### 📖 Notes — Multiplexing / Demultiplexing

**Problem:** one host, one IP address, but many programs (browser, Spotify, Discord, DNS lookups) all talking at once. How does incoming data reach the right program?

- **Multiplexing** (sender): many apps' data is combined onto the same IP and physical connection.
- **Demultiplexing** (receiver): the transport layer reads the **destination port** and hands the data to the right process.

**Ports** = 16-bit numbers (0–65,535) in both TCP and UDP headers identifying a **software process** on a host.

### Ports & the client-server model
- **Servers** listen on **well-known/registered ports** so clients know where to find them (web = 80).
- **Clients** pick a random **ephemeral port** as their **source port**. The server sends replies back to that port.
- Client → Server: **src = ephemeral (e.g., 3022), dst = 80**
- Server → Client: **src = 80, dst = 3022** (the ports flip!)

### Sockets
- **Socket** = `IP address : port` → identifies one application process on one device. Example: `41.199.222.3:80`
- **Socket pair** = client socket + server socket = **4 values** (client IP, client port, server IP, server port). This uniquely identifies **one connection**. Example: `177.41.72.6:3022` ↔ `41.199.222.3:80`
- Two browser tabs to the same server = same server socket, **different client ports** → different socket pairs → different connections.

### UDP — User Datagram Protocol

- **Simple and fast.** No connection setup, no acknowledgments, no retransmission, no ordering, no flow control.
- Provides only **ports** (transport addressing) and an **optional checksum**.

**UDP header — 8 bytes:**
```
 0                16                31
+-----------------+-----------------+
|   Source Port   |  Dest Port      |
+-----------------+-----------------+
|     Length      |   Checksum      |
+-----------------+-----------------+
|              Data...              |
```
- **Length** = header + data (minimum **8**).

### When to use UDP

| Reason | Examples |
|---|---|
| **Performance > completeness** | Streaming video/audio, VoIP, online gaming — humans won't notice a lost packet, and retransmitting an old frame is useless |
| **Short & sweet request/reply** | **DNS**, **DHCP** — if lost, just ask again |
| **Reliability handled by upper layer** | Modern protocols (e.g., QUIC/HTTP3) add TCP-like features on top of UDP |

### 🧠 Why it works this way
- **Why ephemeral client ports?** The client doesn't need to be found — it's the one starting the conversation. It just needs *some* unique port so the server's replies come back to the right tab/app.
- **Why does UDP win for live video?** If frame #500 is lost and TCP retransmits it, frames #501–#520 wait behind it → stutter. UDP just moves on; you see a tiny glitch instead of a freeze.

### 🃏 Flashcards

<details>
<summary><b>What is multiplexing/demultiplexing at Layer 4?</b></summary>

Multiplexing: combining many apps' data onto one IP/connection at the sender. Demultiplexing: using the destination port to deliver received data to the correct process.
</details>

<details>
<summary><b>Port field size and range?</b></summary>

16 bits; 0–65,535.
</details>

<details>
<summary><b>Define a socket.</b></summary>

IP address + port number, e.g. 41.199.222.3:80 — identifies an application process on a device.
</details>

<details>
<summary><b>Define a socket pair. How many elements?</b></summary>

Client socket + server socket; 4 elements (client IP, client port, server IP, server port). Uniquely identifies a connection.
</details>

<details>
<summary><b>Client sends to a web server from port 3022. What are the src/dst ports of the reply?</b></summary>

Src 80, Dst 3022.
</details>

<details>
<summary><b>UDP header size and fields?</b></summary>

8 bytes: Source Port, Destination Port, Length, Checksum (16 bits each).
</details>

<details>
<summary><b>Three types of apps that use UDP?</b></summary>

Streaming/real-time (performance > completeness), short request/reply (DNS, DHCP), apps that handle reliability themselves.
</details>

<details>
<summary><b>UDP Length field = 0x0040. How many bytes of data?</b></summary>

0x40 = 64 total − 8 header = 56 bytes of data.
</details>

---

## 9. Layer 4 — TCP

### 📖 Notes — Features

| Feature | Meaning |
|---|---|
| **Connection-oriented** | Must set up a connection (3-way handshake) before sending data, and tear it down after |
| **Point-to-point** | Exactly two endpoints per connection |
| **Reliable** | Everything arrives, **in order**, no loss, no duplicates (via sequence numbers, ACKs, retransmission) |
| **Full duplex** | Data flows both ways at the same time |
| **Flow control** | Sliding window — receiver says how much it can handle |
| **Congestion control** | Backs off when the network is overloaded |

### TCP Header (20 bytes minimum)

```
 0                   16                                 31
+--------------------+----------------------------------+
|    Source Port     |         Destination Port         |
+--------------------+----------------------------------+
|                Sequence Number (32)                   |
+-------------------------------------------------------+
|             Acknowledgment Number (32)                |
+------+------+---------------+-------------------------+
|Offset| Rsvd |U A P R S F    |       Window (16)       |
|  4   |      |R C S S Y I    |                         |
|      |      |G K H T N N    |                         |
+------+------+---------------+-------------------------+
|     Checksum (16)  |      Urgent Pointer (16)         |
+--------------------+----------------------------------+
|                Options (0–40 bytes)                   |
+-------------------------------------------------------+
```

- **Data Offset** = header length in 32-bit words → **× 4** = bytes (5 → 20, 8 → 32).
- **Flags** (1 = set): **URG, ACK, PSH, RST, SYN, FIN**
  - **SYN** — synchronize sequence numbers (start)
  - **ACK** — acknowledgment number is valid
  - **FIN** — I'm done sending (graceful close)
  - **RST** — abort the connection right now
  - **PSH** — push data to the app immediately
  - **URG** — urgent pointer is valid

### 3-Way Handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN        (SEQ=0)
    S->>C: SYN, ACK   (SEQ=0, ACK=1)
    C->>S: ACK        (SEQ=1, ACK=1)
    Note over C,S: Connection established — data can flow
```

(Those are Wireshark's **relative** sequence numbers. Real ones are random 32-bit values.)

- Each side picks a **random initial sequence number (ISN)** and announces its **initial window size**.
- **SYN consumes one sequence number** even with no data — that's why ACK = ISN + 1.
- The handshake ensures both sides agree before opening, despite loss, duplication, delay or replay.

### Sequence & Acknowledgment Numbers

- **SEQ** = "the byte number of the first byte of data in *this* segment" — tracks what **I'm sending** in my direction.
- **ACK** = "the next byte number I **expect** from you" — tracks what **I've received**.
- **SEQ increases by the number of bytes sent**, not by packets.
- **Golden rule: `ACK = SEQ of segment received + its data length`**
- ACKs don't have to be sent for every packet — one ACK can cover several (cumulative).

**Slide example:** starting SEQ 500, receiver gets 3 packets totalling 2,960 bytes → sends **ACK 3460** (500 is "byte 0"; it has bytes 500–3459 and expects 3460 next).

### Connection Termination

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: FIN, ACK
    S->>C: ACK
    S->>C: FIN, ACK
    C->>S: ACK
    Note over C,S: Closed (both directions)
```

- **Graceful shutdown:** a FIN and an ACK **in each direction** → both sides confirm all data arrived. (Sometimes the middle two combine → 3 packets.)
- **FIN consumes one sequence number** like SYN.
- Connections left open are a **security risk**.
- **RST** = abrupt close (no handshake).

### Window Size & Sliding Window

- **Window** = 16-bit field = the **TCP receive window**: "how many bytes I can accept right now before you need my ACK." Max **65,535** (window scaling option allows more).
- During the handshake each side sets an initial window (deck example: server 5,840, client 65,535 — client is bigger because it receives a lot).
- As the receiver's buffer fills, it **advertises smaller windows** in its ACKs (65,535 → 62,215 → 59,965…) → sender slows down. When it catches up, the window grows again. That's the **sliding window**.

### Zero Window

- Receiver advertises **Window = 0** → "my buffer is full, **stop sending**." (Stuck process, busy CPU.)
- Sender pauses (and sends small zero-window probes).
- When the receiver frees space, it sends a **TCP Window Update** with a bigger window → flow resumes.
- **Zero window = a performance problem on the receiving host**, not the network.

### Retransmission

- If an ACK doesn't come back before the **retransmission timeout (RTO)**, the sender **resends**.
- The timeout is **adaptive** — a fixed timer wouldn't work on the Internet where delay varies wildly.
- TCP measures **RTT** (round-trip time) on each ACK and computes an **exponentially weighted moving average** plus a variance estimate. Recent samples count more.
- Why weighted? RTTs of `45, 50, 47, 48` and `45, 47, 48, 50` both average **47.5 ms**, but the second is **trending up** (network is slowing). Weighting recent samples catches the trend — and lets the timer come back down after a temporary burst.
- Retransmission adds traffic, so TCP must react quickly to congestion to avoid **congestion collapse**.

### 🧠 Why it works this way
- **Why 3 messages, not 2?** Each side has to (1) send its ISN and (2) confirm it got the other's. Server's SYN and ACK ride in one packet, so: SYN → SYN/ACK → ACK = 3.
- **Why count bytes, not packets?** Packets can be split, combined, lost, or arrive out of order. Byte numbers let the receiver put every byte in the exact right spot no matter how it arrived.
- **Why random ISNs?** So old delayed packets from a previous connection don't get mistaken for new ones, and so attackers can't guess sequence numbers to inject data.
- **Why 4 messages to close?** TCP is full duplex — each direction closes independently. "I'm done talking" doesn't mean "I'm done listening."

### 🃏 Flashcards

<details>
<summary><b>Four main features of TCP?</b></summary>

Connection-oriented, point-to-point, reliable (complete & in order), full duplex. (Plus flow & congestion control.)
</details>

<details>
<summary><b>Steps and flags of the 3-way handshake?</b></summary>

SYN → SYN/ACK → ACK.
</details>

<details>
<summary><b>Relative SEQ/ACK values in the handshake?</b></summary>

SYN: SEQ 0 ACK 0. SYN/ACK: SEQ 0 ACK 1. ACK: SEQ 1 ACK 1.
</details>

<details>
<summary><b>What do SEQ and ACK numbers track?</b></summary>

SEQ: bytes sent in my direction (first byte of this segment). ACK: next byte I expect to receive.
</details>

<details>
<summary><b>Formula for the ACK number?</b></summary>

ACK = received segment's SEQ + its data length.
</details>

<details>
<summary><b>SEQ/ACK field size?</b></summary>

32 bits each.
</details>

<details>
<summary><b>Which flag closes gracefully? Abruptly?</b></summary>

FIN (graceful). RST (abrupt).
</details>

<details>
<summary><b>What does the Window field tell the sender?</b></summary>

How many bytes the receiver can accept before it must wait for an acknowledgment (receive window).
</details>

<details>
<summary><b>What is a TCP Zero Window?</b></summary>

The receiver advertises window 0 — its buffer is full, so the sender must pause. A Window Update resumes flow. Indicates a performance problem on the receiver.
</details>

<details>
<summary><b>Why is TCP retransmission adaptive?</b></summary>

Internet delays vary widely; TCP uses a weighted moving average of measured RTTs (plus variance) so the timeout tracks current conditions.
</details>

<details>
<summary><b>Data Offset = 8. TCP header length?</b></summary>

32 bytes (8 × 4).
</details>

<details>
<summary><b>Name the 6 classic TCP flags.</b></summary>

URG, ACK, PSH, RST, SYN, FIN.
</details>

### 🎮 Activity: SEQ/ACK Fill-In (relative numbers)

A client opens a connection, sends a 350-byte HTTP request, and the server replies with 1460 + 1460 + 500 bytes.

| # | Direction | Flags | SEQ | ACK | Data len |
|---|---|---|---|---|---|
| 1 | C → S | SYN | 0 | 0 | 0 |
| 2 | S → C | SYN, ACK | 0 | **?** | 0 |
| 3 | C → S | ACK | **?** | **?** | 0 |
| 4 | C → S | PSH, ACK | 1 | 1 | 350 |
| 5 | S → C | ACK | 1 | **?** | 0 |
| 6 | S → C | ACK | 1 | 351 | 1460 |
| 7 | S → C | ACK | **?** | 351 | 1460 |
| 8 | S → C | PSH, ACK | **?** | 351 | 500 |
| 9 | C → S | ACK | **?** | **?** | 0 |
| 10 | C → S | FIN, ACK | 351 | **?** | 0 |
| 11 | S → C | FIN, ACK | **?** | **?** | 0 |
| 12 | C → S | ACK | **?** | **?** | 0 |

<details>
<summary>▶ Answers</summary>

| # | SEQ | ACK | Why |
|---|---|---|---|
| 2 | 0 | **1** | SYN counts as 1 byte |
| 3 | **1** | **1** | |
| 5 | 1 | **351** | 1 + 350 |
| 7 | **1461** | 351 | 1 + 1460 |
| 8 | **2921** | 351 | 1461 + 1460 |
| 9 | **351** | **3421** | 2921 + 500 |
| 10 | 351 | **3421** | |
| 11 | **3421** | **352** | client's FIN counts as 1 byte |
| 12 | **352** | **3422** | server's FIN counts as 1 byte |
</details>

### 🎮 Activity: Absolute Numbers
Client ISN = **1000**, Server ISN = **5000**. Fill in: SYN, SYN/ACK, ACK, then the client sends **200 bytes**. What ACK does the server send?

<details>
<summary>▶ Answer</summary>

- SYN: SEQ 1000
- SYN/ACK: SEQ 5000, ACK 1001
- ACK: SEQ 1001, ACK 5001
- Client data: SEQ 1001, 200 bytes
- Server ACK: **1201**
</details>

---

## 10. DHCP

### 📖 Notes

**DHCP (Dynamic Host Configuration Protocol)** automatically gives a client what it needs to communicate:
1. **IP address**
2. **Subnet mask**
3. **Default gateway**
4. **DNS server**

(+ lease time.) No typing settings into a café's Wi-Fi.

**Transport:** **UDP** (connectionless). **Server port 67, client port 68** (inherited from BOOTP). **No ephemeral port** — both are fixed.

**Two operation phases:**
1. **Initialization** — request, receive, confirm an IP assignment (DORA)
2. **Renewal** — keep using the lease (renew / rebind)

### DORA

```mermaid
sequenceDiagram
    participant C as Client (no IP)
    participant S as DHCP Server
    C->>S: DISCOVER  (broadcast)<br/>0.0.0.0:68 → 255.255.255.255:67
    S->>C: OFFER     "How about 192.168.1.10?"
    C->>S: REQUEST   "Yes, I'd like 192.168.1.10"
    S->>C: ACK       "It's yours for X hours" (recorded in DB)
```

| Step | Who → Who | Src MAC → Dst MAC | Src IP → Dst IP | Purpose |
|---|---|---|---|---|
| **Discover** | Client → all | client → **FF:FF:FF:FF:FF:FF** | **0.0.0.0 → 255.255.255.255** | "Is there a DHCP server out there?" ("shout into the wilderness") |
| **Offer** | Server → client | server → client MAC | server IP → **offered IP** (per deck; may be broadcast depending on client flags) | Offers an IP lease |
| **Request** | Client → server | client → broadcast (typically) | 0.0.0.0 → 255.255.255.255 (typically) | "Yes, I want that IP" (broadcast lets other servers know they weren't chosen) |
| **Ack** | Server → client | server → client | server → client's new IP | Confirms; server records the lease |

### Leases

How long? **It depends on how often clients come and go.**

| Subnet type | Lease | Why |
|---|---|---|
| **Static** (lab PCs) | Hours / days | Less broadcast traffic, fewer address changes |
| **Dynamic** (Dining Hall Wi-Fi) | Minutes | Server doesn't hold IPs for people who already left → pool doesn't run out |

### Renewal & Rebinding

| Timer | Default | What the client does |
|---|---|---|
| **T1 — Renewal** | **50%** of lease | **Unicast** DHCPREQUEST to *its* server. If OK → DHCPACK, lease clock restarts |
| **T2 — Rebinding** | **87.5%** of lease | No answer from original server → **broadcast** DHCPREQUEST to **any** DHCP server to keep the same IP |
| **Expiration** | 100% | IP released; all TCP/IP stops except sending new **DISCOVER** broadcasts |

### DHCP Header Fields

| Field | Meaning |
|---|---|
| **OpCode** | Request (1) or Reply (2) |
| Hardware Type | Type of hardware address (1 = Ethernet) |
| Hardware Length | Length of HW address (6 for MAC) |
| Hops | Used by **relay agents** |
| **Transaction ID** | Random number that **pairs requests with responses** |
| Seconds Elapsed | Since client first asked |
| Flags | Unicast vs broadcast replies |
| **Client IP (ciaddr)** | Client's current IP (0.0.0.0 during DORA) |
| **Your IP (yiaddr)** | **IP being offered/assigned** by the server |
| Server IP (siaddr) | DHCP server's IP |
| Gateway IP (giaddr) | Gateway / relay agent IP |
| **Client Hardware Address** | Client's MAC |
| Server Host Name, Boot File | Optional |
| **Options** | Extras — **option 53 (Message Type) is the only required one** |

**Option 53 message types:** 1 Discover · 2 Offer · 3 Request · 4 Decline · 5 ACK · 6 NAK · 7 Release · 8 Inform

### 🧠 Why it works this way
- **Why 0.0.0.0 and 255.255.255.255?** The client has no IP and doesn't know the network — the only thing it *can* do is broadcast to everyone at both Layer 2 and Layer 3.
- **Why UDP?** It's a tiny request/reply. And TCP needs an IP address to do a handshake — which the client doesn't have yet!
- **Why renew at 50% instead of 99%?** Safety margin. If the server is down, there's still half the lease left to keep trying, then fall back to *any* server at 87.5%.
- **Why the Transaction ID?** Many clients might be doing DORA at once on the same broadcast domain; the ID matches each reply to its request.

### 🃏 Flashcards

<details>
<summary><b>Four things DHCP gives a client?</b></summary>

IP address, subnet mask, default gateway, DNS server.
</details>

<details>
<summary><b>DHCP transport and ports?</b></summary>

UDP; server 67, client 68.
</details>

<details>
<summary><b>What does DORA stand for?</b></summary>

Discover, Offer, Request, Acknowledge.
</details>

<details>
<summary><b>Src/dst IP and dst MAC of a DHCP Discover?</b></summary>

0.0.0.0 → 255.255.255.255; dst MAC FF:FF:FF:FF:FF:FF.
</details>

<details>
<summary><b>Two DHCP operation phases?</b></summary>

Initialization (DORA) and Renewal (renew/rebind).
</details>

<details>
<summary><b>T1 and T2 default percentages?</b></summary>

T1 renewal = 50%; T2 rebinding = 87.5%.
</details>

<details>
<summary><b>Renewal vs rebinding — unicast or broadcast?</b></summary>

Renewal: unicast to the original server. Rebinding: broadcast to any DHCP server.
</details>

<details>
<summary><b>What happens when a lease expires?</b></summary>

The client releases the IP, all TCP/IP stops except DISCOVER broadcasts.
</details>

<details>
<summary><b>Which DHCP field carries the offered IP?</b></summary>

"Your IP Address" (yiaddr).
</details>

<details>
<summary><b>The only required DHCP option?</b></summary>

Option 53 — DHCP Message Type.
</details>

<details>
<summary><b>What does the Transaction ID do?</b></summary>

Random number that matches requests with responses.
</details>

<details>
<summary><b>Short or long lease for a busy café Wi-Fi?</b></summary>

Short (minutes) — clients come and go, so leases free up quickly.
</details>

### 🎮 Activity: Lease Math
1. Lease = 8 hours. When does the client try to renew? Rebind?
2. Lease = 24 hours?
3. Lease = 10 minutes?
4. Lease = 8 days?

<details>
<summary>▶ Answers</summary>

1. T1 = **4 h**, T2 = **7 h**
2. T1 = **12 h**, T2 = **21 h**
3. T1 = **5 min**, T2 = **8.75 min (8 min 45 s)**
4. T1 = **4 days**, T2 = **7 days**

Trick: 87.5% = 7/8. So T2 = lease × 7 ÷ 8.
</details>

---

## 11. DNS

### 📖 Notes

**Why DNS?** Humans remember names (`champlain.edu`); networks route on IPs. DNS resolves names → IPs (and more). It's a **distributed, hierarchical** database — no single server knows everything.

### Hierarchy

```
                       . (Root)
         ┌─────────────┼─────────────┐
       .com          .edu          .org        ← Top-Level Domain (TLD) servers
         │             │             │
     google.com   champlain.edu  wireshark.org ← Authoritative servers
```

| Level | Knows |
|---|---|
| **Root** | Where the **TLD** servers are |
| **TLD** (.com, .edu, .org, .uk) | Where each domain's **authoritative** servers are |
| **Authoritative** | The actual **records** for its domain |

### Resource Records (RRs)

Every record has: **Name** (FQDN) · **Type** · **TTL** (seconds it can be cached) · **Value**

| Type | Name | Value |
|---|---|---|
| **A** | hostname | **IPv4 address** |
| **AAAA** | hostname | IPv6 address |
| **NS** | domain (`champlain.edu`) | hostname of its **authoritative name server** — used to route queries |
| **CNAME** | **alias** (`www.champlain.com`) | **canonical (real) name** |
| **MX** | domain | **mail server** for the domain |
| PTR | IP (reverse) | hostname |

### Iterative vs Recursive

```mermaid
sequenceDiagram
    participant C as Client (stub resolver)
    participant L as Local DNS Server
    participant R as Root
    participant T as .org TLD
    participant A as wireshark.org Authoritative
    C->>L: Recursive query: A record for wireshark.org?
    L->>R: Iterative: wireshark.org?
    R-->>L: Referral → ask .org TLD
    L->>T: Iterative: wireshark.org?
    T-->>L: Referral → ask wireshark.org's NS
    L->>A: Iterative: wireshark.org?
    A-->>L: A record = (IP address), TTL
    L-->>C: Answer (and caches it for TTL)
```

| | **Recursive** | **Iterative** |
|---|---|---|
| Server's reply | **The final answer** — the server does all the work | **A referral** — "I don't know, ask *that* server" |
| Typical use | Client → local DNS server | Local DNS server → root/TLD/authoritative |

### DNS Protocol

- Request/response, "short and sweet" → **UDP port 53** (server) + ephemeral client port. Lost query? Just ask again.
- **TCP 53** for **zone transfers** (and large responses).
- Like DHCP's Transaction ID, DNS has an **ID number** to match queries and responses.

### DNS Header (12 bytes)

| Field | Meaning |
|---|---|
| **ID** | Matches query ↔ response |
| **QR** | 0 = Query, 1 = Response |
| Opcode | Standard query = 0 |
| **AA** | Authoritative Answer — is this from the domain's authoritative server? |
| TC | Truncated |
| **RD** | Recursion **Desired** (client asks for it) |
| **RA** | Recursion **Available** (server supports it) |
| RCODE | 0 = No error, 3 = NXDOMAIN (name doesn't exist) |
| QDCOUNT / ANCOUNT / NSCOUNT / ARCOUNT | # of questions / answers / authority / additional records |

**Reading the deck's capture:** Query: UDP 53, standard query, RD=1, 1 question, "A record of wireshark.org?" → Response: **same ID**, QR=1, RD=1, RA=1, **AA=0** (not authoritative — the local server got it from someone else), 1 answer: A record with IP and **TTL**.

### Caching & TTL
- Like ARP, asking the same thing repeatedly is wasteful (how many times a day does Champlain resolve google.com?).
- Each record's **TTL** (seconds) = how long a resolver may cache it.
- **Long TTL** → fewer queries to the server. **Short TTL** → changes (e.g., a new IP) propagate faster.
- Admins balance the two. Moving a server next week? **Lower the TTL now.**

### 🧠 Why it works this way
- **Why hierarchical/distributed?** One server for the whole Internet would be a single point of failure and couldn't handle the load. Splitting by level means each server only knows a tiny slice.
- **Why does the local server do recursion for you?** It caches results for *everyone* on campus, so the second person asking for google.com gets an instant answer.
- **AA = 0 in your response is normal** — your local server answered from a cache or by asking others. Only the domain's own server can say AA = 1.

### 🃏 Flashcards

<details>
<summary><b>Three levels of the DNS hierarchy?</b></summary>

Root, Top-Level Domain (TLD), Authoritative.
</details>

<details>
<summary><b>Four parts of a resource record?</b></summary>

Name (FQDN), Type, TTL, Value.
</details>

<details>
<summary><b>A vs CNAME vs NS vs MX?</b></summary>

A: hostname → IPv4. CNAME: alias → canonical name. NS: domain → its authoritative name server. MX: domain → mail server.
</details>

<details>
<summary><b>Iterative vs recursive query?</b></summary>

Iterative: server returns a referral to another server. Recursive: server does all the lookups and returns the final answer.
</details>

<details>
<summary><b>DNS port and transport?</b></summary>

UDP 53 (TCP 53 for zone transfers/large responses).
</details>

<details>
<summary><b>What do RD and RA mean?</b></summary>

RD = Recursion Desired (client). RA = Recursion Available (server).
</details>

<details>
<summary><b>What does AA = 0 mean in a response?</b></summary>

The answer did not come from the domain's authoritative server (e.g., from cache or another server).
</details>

<details>
<summary><b>How does a client match a DNS response to its query?</b></summary>

The DNS ID (transaction ID) field.
</details>

<details>
<summary><b>Long vs short TTL trade-off?</b></summary>

Long: fewer queries/less load. Short: changes propagate faster.
</details>

<details>
<summary><b>DNS header size?</b></summary>

12 bytes.
</details>

---

## 12. HTTP

### 📖 Notes

**3 foundations of the web:**
1. **HTML** — consistent formatting of documents
2. **URLs** — address to uniquely locate any resource
3. **HTTP** — protocol for exchanging them

**HTTP runs over TCP** (port **80**) because it needs reliable, ordered, error-checked delivery across a complex network.

### Decoding a URL

```
  http://www.test.com:8080/cncs/cyber.html?first=adam&last=g#top
  \__/   \__________/ \__/\______________/\________________/\_/
scheme      host      port      path            query       fragment
```

| Part | Meaning |
|---|---|
| **Scheme** | Protocol (`http`, `https`, `ftp`) |
| **Host** | Server name (resolved via DNS) or IP |
| **Port** | Optional — defaults to 80 for http, 443 for https |
| **Path** | Resource location **starting at the web root** |
| **Query string** | `?key=value&key=value` — data sent with GET |
| **Fragment** | `#section` — jump within the page (never sent to server) |

**Absolute vs relative:**
- Absolute: includes the domain — `http://www.mysite.com/graphics/image.png` (required for linking to other sites)
- Relative: just the path — `/graphics/image.png` (only for your own site)

**Web root:** URL paths start at the web root folder, **not** the filesystem root.
- Apache/Linux: `/var/www/html` · IIS/Windows: `C:\InetPub`
- `http://test.com/cncs/cyber.html` → Apache file: `/var/www/html/cncs/cyber.html`
- `http://test.com/var/www/html/cncs/cyber.html` would look for `/var/www/html/var/www/html/cncs/cyber.html` ❌

### HTTP Message Structure

Both request and response have the **same shape**:

```
<start line>\r\n
<header>: <value>\r\n
<header>: <value>\r\n
\r\n                       ← blank line = end of headers
<body (optional)>
```

**Start line:** request = **what to do**; response = **what happened**.

**Request example:**
```http
GET /tutorials/other/top-20-mysql-best-practices/ HTTP/1.1
Host: net.tutsplus.com
User-Agent: Mozilla/5.0 (Windows NT 6.1) Firefox/3.5.5
Accept: text/html,application/xhtml+xml
Accept-Language: en-us,en;q=0.5
Accept-Encoding: gzip,deflate
Connection: keep-alive
Cookie: PHPSESSID=r2t5uvjq435r4q7ib3vtdjq120

```
Request line = **METHOD  PATH  VERSION**. Everything after it until the blank line is headers.

**Response example:**
```http
HTTP/1.1 200 OK
Date: Sat, 28 Nov 2009 04:36:25 GMT
Server: LiteSpeed
Cache-Control: max-age=3600, public
Content-Type: text/html; charset=UTF-8
Last-Modified: Sat, 28 Nov 2009 03:50:37 GMT
Content-Encoding: gzip

<!DOCTYPE html> ...
```
Status line = **VERSION  STATUS-CODE  REASON-PHRASE**. Headers until the blank line, then the content (body).

### Common Methods

| Method | Does |
|---|---|
| **GET** | Retrieve a resource |
| **POST** | Send data to the server (forms, logins, uploads) |
| HEAD | Like GET but headers only |
| PUT | Upload/replace a resource |
| DELETE | Remove a resource |
| OPTIONS | Ask which methods are allowed |

### Status Codes

| Range | Category | Codes to know |
|---|---|---|
| 1xx | Informational | 100 Continue |
| 2xx | Success | **200 OK** |
| 3xx | Redirection | 301, 302, **304 Not Modified** |
| 4xx | **Client** error | **400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found** |
| 5xx | **Server** error | 500 Internal Server Error, 503 Service Unavailable |

### Headers

**Request headers:**
| Header | Purpose |
|---|---|
| **Host** | Domain the browser wants — **the ONLY required header in HTTP/1.1** (one IP can host many sites) |
| User-Agent | Browser, OS, etc. |
| Accept-Language | Preferred language |
| Accept-Encoding | Supports gzip compression? |
| **If-Modified-Since** | "I have it cached from this date — changed since?" → if not, **304 Not Modified** |
| Referer | Page you came from (where you clicked the link) |
| Cookie | Session/state data |

**Response headers:**
| Header | Purpose |
|---|---|
| **Cache-Control** | How long to cache (`max-age`) or not at all (`no-cache`) |
| **Content-Type** | What the data is (`text/html`) → browser knows how to display it |
| **Last-Modified** | When the page last changed (pairs with If-Modified-Since / 304) |
| Server, Date, Content-Encoding | Server software, timestamp, compression |

### GET vs POST

**GET** puts data in the URL's **query string**:
```http
GET /test/demo_form.asp?first_name=adam&last_name=goldstein HTTP/1.1
Host: demo-site.com
```
**POST** puts data in the **body**:
```http
POST /test/demo_form.asp HTTP/1.1
Host: demo-site.com

first_name=adam&last_name=goldstein
```

| | GET | POST |
|---|---|---|
| Data location | URL (query string) | Request body |
| Cached | Can be | Never |
| Browser history | Stays | Doesn't |
| Bookmarkable | Yes | No |
| Length limit | Yes | No |
| Sensitive data | **Never** | Use POST (+ HTTPS!) |

> ⚠️ POST hides data from the URL bar, **not from Wireshark**. Over plain HTTP, POST bodies are readable in a capture. Only HTTPS encrypts them.

### 🧠 Why it works this way
- **Why is Host required?** One server IP can host hundreds of websites (virtual hosting). The IP gets you to the box; the Host header tells it *which site*.
- **Why 304 exists:** saves bandwidth. Browser: "I have this from Tuesday." Server: "Unchanged — use your copy." No body sent.
- **Why the blank line?** It's how the receiver knows headers are over and the body begins.

### 🃏 Flashcards

<details>
<summary><b>3 foundations of the web?</b></summary>

HTML (formatting), URLs (addressing), HTTP (transfer protocol).
</details>

<details>
<summary><b>HTTP uses which transport and port?</b></summary>

TCP port 80.
</details>

<details>
<summary><b>Parts of an HTTP message?</b></summary>

Start line, headers, blank line, optional body.
</details>

<details>
<summary><b>Format of a request line? Response status line?</b></summary>

Request: METHOD PATH VERSION (e.g., GET /index.html HTTP/1.1). Response: VERSION CODE REASON (e.g., HTTP/1.1 200 OK).
</details>

<details>
<summary><b>The only required HTTP/1.1 request header?</b></summary>

Host
</details>

<details>
<summary><b>What triggers a 304?</b></summary>

An If-Modified-Since request header where the resource hasn't changed since that date.
</details>

<details>
<summary><b>4xx vs 5xx?</b></summary>

4xx = client error. 5xx = server error.
</details>

<details>
<summary><b>401 vs 403 vs 404?</b></summary>

401 Unauthorized (need to authenticate), 403 Forbidden (authenticated or not, no access), 404 Not Found.
</details>

<details>
<summary><b>Where does GET put form data? POST?</b></summary>

GET: URL query string after `?`. POST: request body.
</details>

<details>
<summary><b>Purpose of Content-Type and Cache-Control?</b></summary>

Content-Type: tells the browser what kind of data it's getting. Cache-Control: how long (or whether) to cache.
</details>

<details>
<summary><b>Apache web root? URL /a/b.html maps to?</b></summary>

/var/www/html → /var/www/html/a/b.html
</details>

### 🎮 Activity: Dissect It

```http
POST /login.php HTTP/1.1
Host: portal.example.edu
User-Agent: Mozilla/5.0
Referer: http://portal.example.edu/index.html
Content-Type: application/x-www-form-urlencoded

user=jsmith&pass=Winter2026!
```
1. Method? Path? HTTP version?
2. Which header is required?
3. What page was the user on before?
4. Where is the form data and why is that better than GET?
5. What's the big security problem here?
6. If the password were wrong, which status code range would you expect?

<details>
<summary>▶ Answers</summary>

1. POST, `/login.php`, HTTP/1.1
2. `Host`
3. `http://portal.example.edu/index.html` (Referer)
4. In the **body** → not in the URL, history, bookmarks, or cache
5. It's **plain HTTP** — anyone capturing traffic sees the password in cleartext. Should be HTTPS.
6. **4xx** (likely 401 or 403) — or a 200/302 back to the login page, depending on the app
</details>

---

## 13. HTTPS, Cryptography & TLS

### 📖 Notes — Terms

| Term | Meaning |
|---|---|
| **Cryptography** | "Lock and key" protecting data by disguise |
| Cryptographer / Cryptanalyst | Builds the lock / tries to break it |
| Cryptology | Study of both |
| **Cipher** | Method to disguise text |
| **Plaintext / Ciphertext** | Original / disguised text |
| **Encrypt / Decrypt** | Disguise / remove disguise |
| **Algorithm** | Step-by-step procedure (the flowchart) |
| **Key** | The info that determines the algorithm's output |
| **Hash function** | Takes any-size data → fixed-size output |
| **Message digest** | The output of a hash |

**CIA + NR:**
- **C**onfidentiality — keep data private (encryption)
- **I**ntegrity — prove it wasn't changed (hashing)
- **A**uthentication — prove who you are
- **N**on-**R**epudiation — proof someone did something; they can't deny it

### Symmetric vs Asymmetric

| | **Symmetric** (secret key) | **Asymmetric** (public key) |
|---|---|---|
| Keys | **One shared secret key** — same key encrypts & decrypts | **Key pair**: public (anyone) + private (owner only) |
| Rule | Both sides must have the secret | Encrypted with public → only private can decrypt. Encrypted with private → only public can decrypt |
| **Pros** | **Fast, simple, very effective** | **No need to exchange a secret key** |
| **Cons** | **Key exchange** & keeping keys private | **Slow**, more processing |
| Used for | Bulk data | Starting a session / exchanging keys, signatures |

**Best of both worlds:** use **asymmetric to start** and **securely share a symmetric key**, then use **symmetric for the data**. That's how **SSL/TLS (HTTPS)** and **SSH** work.

### Digital Certificates

How do you trust that a public key really belongs to `bank.com`? A **digital certificate** identifies a subject (user/server) and contains:
- Organization name
- **Issuer** (the Certificate Authority that signed it)
- Subject's email & country
- **The subject's public key**

The browser trusts the cert because a **trusted CA signed it** (with the CA's private key; the browser verifies with the CA's public key, which is built into the OS/browser).

### TLS Handshake (simplified)

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as Server (TCP 443)
    Note over C,S: TCP 3-way handshake first
    C->>S: ClientHello (TLS versions, cipher suites, random)
    S->>C: ServerHello (chosen cipher, random)
    S->>C: Certificate (server's public key, signed by CA)
    Note over C: Verify cert against trusted CAs
    C->>S: Key exchange — establishes shared SECRET (symmetric) key<br/>protected using asymmetric crypto
    C->>S: Finished (encrypted)
    S->>C: Finished (encrypted)
    Note over C,S: All HTTP data now encrypted with the SYMMETRIC session key
```

**In one breath:** exchange certificates/public keys → use public/private keys to build an encrypted tunnel → create a symmetric secret key and send it through → use the symmetric key for all data.

### 🧠 Why it works this way
- **Why not only asymmetric?** Too slow for bulk data like video.
- **Why not only symmetric?** You'd have to get the secret key to the server somehow *before* you have a secure channel — chicken and egg. Asymmetric solves that one problem, then gets out of the way.
- **Why certificates?** Without them, an attacker in the middle could hand you *their* public key and you'd happily encrypt to them.

### 🃏 Flashcards

<details>
<summary><b>Plaintext vs ciphertext?</b></summary>

Plaintext: original. Ciphertext: encrypted/disguised.
</details>

<details>
<summary><b>What is a hash function / message digest?</b></summary>

A hash turns any-size data into a fixed-size output; that output is the message digest. Used for integrity.
</details>

<details>
<summary><b>What do C, I, A, NR stand for?</b></summary>

Confidentiality, Integrity, Authentication, Non-Repudiation.
</details>

<details>
<summary><b>Symmetric encryption: definition, pro, con?</b></summary>

One shared secret key encrypts and decrypts. Pro: fast/simple. Con: securely exchanging and protecting the key.
</details>

<details>
<summary><b>Asymmetric encryption: definition, pro, con?</b></summary>

Public/private key pair; what one encrypts only the other decrypts. Pro: no secret key exchange. Con: slow, CPU-heavy.
</details>

<details>
<summary><b>You encrypt with Bob's public key. Who can decrypt?</b></summary>

Only Bob, with his private key.
</details>

<details>
<summary><b>How does TLS use both types?</b></summary>

Asymmetric to authenticate and safely establish a symmetric session key; symmetric to encrypt the actual data.
</details>

<details>
<summary><b>What is the role of a digital certificate in TLS?</b></summary>

Binds a server's identity to its public key, signed by a trusted CA, so the client can trust the key.
</details>

<details>
<summary><b>HTTPS port?</b></summary>

TCP 443.
</details>

<details>
<summary><b>In a Wireshark capture of HTTPS, can you read the HTTP headers?</b></summary>

No — after the handshake you only see "Application Data" (encrypted). You can still see IPs, ports, the TLS handshake, and the certificate.
</details>

---

## 🦈 Wireshark Filter Cheat Sheet

| Goal | Filter |
|---|---|
| ARP only | `arp` |
| ARP requests / replies | `arp.opcode == 1` / `arp.opcode == 2` |
| Possible ARP spoofing | `arp.duplicate-address-detected` |
| Traffic to/from a MAC | `eth.addr == aa:bb:cc:dd:ee:ff` |
| Broadcast frames | `eth.dst == ff:ff:ff:ff:ff:ff` |
| VLAN-tagged frames | `vlan` · `vlan.id == 20` |
| Traffic to/from an IP | `ip.addr == 192.168.1.10` |
| Low TTL | `ip.ttl < 10` |
| ICMP (ping, TTL exceeded) | `icmp` |
| IPv6 / ICMPv6 / Neighbor Discovery | `ipv6` · `icmpv6` |
| TCP port | `tcp.port == 80` |
| SYN only (new connections) | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| SYN/ACK | `tcp.flags.syn == 1 && tcp.flags.ack == 1` |
| FIN / RST | `tcp.flags.fin == 1` / `tcp.flags.reset == 1` |
| Retransmissions | `tcp.analysis.retransmission` |
| Zero window | `tcp.analysis.zero_window` |
| Window updates | `tcp.analysis.window_update` |
| Any TCP problems | `tcp.analysis.flags` |
| UDP | `udp` |
| DHCP | `dhcp` (older versions: `bootp`) |
| DNS | `dns` · `dns.flags.response == 0` (queries) · `dns.qry.name contains "google"` |
| HTTP | `http` · `http.request.method == "POST"` · `http.response.code == 404` |
| TLS handshakes | `tls.handshake` · `tls.handshake.type == 1` (ClientHello) |

**Handy moves:**
- **Statistics → Conversations** — who talked to whom
- **Right-click → Follow → TCP Stream** — read an HTTP conversation as text
- **Statistics → Flow Graph** — draw SEQ/ACK arrows
- Turn **relative sequence numbers** on/off: Edit → Preferences → Protocols → TCP
- Expand each layer in the packet details pane — it's literally the encapsulation stack

### 🔍 Capture Investigation Checklist (Part 2)
When handed a `.pcap`, work through:
1. **Who's who?** Statistics → Endpoints / Conversations. Find the client, server, gateway.
2. **ARP:** who asked for whom? Is the client ARPing for the gateway (remote dest) or the host (local)?
3. **DHCP:** find DORA. What IP was offered (`Your IP`)? Lease time? Gateway/DNS options? Transaction ID matching?
4. **DNS:** what name was queried? Record type? Answer IP? TTL? RD/RA/AA flags? IDs match?
5. **TCP:** find the handshake. Client ephemeral port? Window sizes? Then follow SEQ/ACK. Any retransmissions, zero windows, RSTs?
6. **HTTP:** method, path, Host header, status code. GET or POST? Any credentials visible?
7. **TLS:** ClientHello/ServerHello, certificate → then encrypted Application Data.
8. **IP header:** TTL (guess OS & hops), protocol number, header length.

---

## 🔧 Packet Tracer Command Cheat Sheet

### VLANs & trunks (switch)
```
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name ENGINEERING
Switch(config-vlan)# vlan 20
Switch(config-vlan)# name MARKETING
Switch(config-vlan)# exit

! Access port for a PC
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10

! Trunk to another switch / router
Switch(config)# interface gi0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20

Switch# show vlan brief
Switch# show interfaces trunk
Switch# show mac address-table
```

### Router-on-a-stick (inter-VLAN routing)
```
Router(config)# interface g0/0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface g0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# interface g0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
```

### Router interface & static route
```
Router(config)# interface g0/1
Router(config-if)# ip address 10.0.0.1 255.255.255.252
Router(config-if)# no shutdown
Router(config)# ip route 192.168.4.0 255.255.255.0 10.0.0.2
Router(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2        ! default route
Router# show ip route
Router# show ip interface brief
```

### RIPv2 / OSPF
```
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# no auto-summary
Router(config-router)# network 192.168.10.0
Router(config-router)# network 10.0.0.0

Router(config)# router ospf 1
Router(config-router)# network 192.168.10.0 0.0.0.255 area 0
Router(config-router)# network 10.0.0.0 0.0.0.3 area 0
```
(OSPF uses a **wildcard mask** = inverse of the subnet mask: /24 → `0.0.0.255`, /30 → `0.0.0.3`.)

### DHCP server on a router
```
Router(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
Router(config)# ip dhcp pool ENG
Router(dhcp-config)# network 192.168.10.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.10.1
Router(dhcp-config)# dns-server 8.8.8.8
Router# show ip dhcp binding

! If the DHCP server is on a DIFFERENT subnet (broadcasts don't cross routers):
Router(config-subif)# ip helper-address <DHCP server IP>
```

### NAT overload (PAT)
```
Router(config)# access-list 1 permit 192.168.0.0 0.0.255.255
Router(config)# interface g0/0
Router(config-if)# ip nat inside
Router(config)# interface g0/1
Router(config-if)# ip nat outside
Router(config)# ip nat inside source list 1 interface g0/1 overload
Router# show ip nat translations
```

### PC side (Command Prompt)
```
ipconfig /all          ipconfig /release      ipconfig /renew
arp -a                 ping 192.168.10.1      tracert 8.8.8.8
nslookup www.champlain.edu
```

### 🛠 Troubleshooting order
1. Interface **up**? (`no shutdown`, green lights)
2. Right **VLAN** on the access port? Trunk **allowed** the VLAN?
3. PC has the right **IP/mask/gateway**? Gateway = router subinterface IP?
4. Router has a **route** to the destination (and the destination router has a route **back**)?
5. DHCP across subnets → **ip helper-address**?
6. NAT → inside/outside on the right interfaces?

---

## 📝 Practice Test — Part 1

> Set a timer. Write answers on paper first. Then check.

### A. Multiple Choice (1 pt each)

**1.** Which OSI layer is responsible for logical addressing and routing?
a) Data Link b) Network c) Transport d) Session

**2.** The first 24 bits of a MAC address are the:
a) Host ID b) VLAN ID c) OUI d) Subnet ID

**3.** An ARP request is sent to which destination MAC?
a) The gateway's MAC b) 00:00:00:00:00:00 c) FF:FF:FF:FF:FF:FF d) The target's MAC

**4.** Host 192.168.1.5/24 wants to send to 172.16.8.8. It sends an ARP request for:
a) 172.16.8.8 b) Its default gateway's IP c) 255.255.255.255 d) Nothing — it already knows

**5.** Which port type carries multiple VLANs between switches?
a) Access b) Native c) Trunk d) Console

**6.** The 802.1Q VLAN ID field is how many bits?
a) 8 b) 12 c) 16 d) 32

**7.** What happens when a router receives a packet and decrements the TTL to 0?
a) Forwards it with TTL 255 b) Drops it and may send ICMP Time Exceeded c) Sends it back d) Fragments it

**8.** RIPv2 chooses routes based on:
a) Bandwidth b) Delay c) Hop count d) Cost

**9.** Which is a link-state routing protocol?
a) RIP b) OSPF c) ARP d) DHCP

**10.** PAT tracks sessions using:
a) Destination MAC b) Source port c) TTL d) VLAN ID

**11.** Which IPv6 field replaces IPv4's TTL?
a) Flow Label b) Next Header c) Hop Limit d) Traffic Class

**12.** Which is a correctly compressed form of `fe80:0000:0000:0000:0200:f8ff:fe21:67cf`?
a) `fe80::200:f8ff:fe21:67cf` b) `fe8::2:f8ff:fe21:67cf` c) `fe80:::200:f8ff:fe21:67cf` d) `fe80::0200::f8ff:fe21:67cf`

**13.** Which of these is the **broadcast** address for 10.10.10.64/27?
a) 10.10.10.95 b) 10.10.10.127 c) 10.10.10.96 d) 10.10.10.63

**14.** Which uses UDP?
a) HTTP b) SSH c) DNS queries d) HTTPS

**15.** A socket pair contains:
a) 2 values b) 3 values c) 4 values d) 6 values

**16.** Which TCP flag(s) appear in the 2nd packet of the 3-way handshake?
a) SYN b) ACK c) SYN, ACK d) FIN, ACK

**17.** A receiver advertises a window of 0. This means:
a) Connection closed b) Its receive buffer is full c) Network congestion d) Packet loss

**18.** In DORA, what is the source IP of the Discover?
a) 255.255.255.255 b) 127.0.0.1 c) 0.0.0.0 d) The gateway

**19.** By default, a DHCP client begins rebinding at:
a) 25% b) 50% c) 87.5% d) 100%

**20.** A DNS server replies "I don't know, ask the .com TLD server." This is a(n):
a) Recursive response b) Iterative response (referral) c) Zone transfer d) Authoritative answer

**21.** Which DNS record maps an alias to a canonical name?
a) A b) MX c) NS d) CNAME

**22.** Which is the ONLY required request header in HTTP/1.1?
a) User-Agent b) Host c) Cookie d) Accept

**23.** Status code 403 means:
a) Not Found b) Unauthorized c) Forbidden d) Bad Request

**24.** Which statement about GET is TRUE?
a) Data is in the body b) It is never cached c) It can be bookmarked d) It has no length limit

**25.** The main DISADVANTAGE of symmetric encryption is:
a) Slow b) Key exchange c) Needs certificates d) Can't encrypt large data

**26.** In TLS, the bulk HTTP data is encrypted using:
a) The server's private key b) The CA's public key c) A symmetric session key d) A hash

<details>
<summary>▶ Answer Key — Multiple Choice</summary>

| # | Ans | Why |
|---|---|---|
| 1 | b | Layer 3 = logical addressing + routing |
| 2 | c | OUI = vendor ID |
| 3 | c | Broadcast — you don't know who has it |
| 4 | b | Remote destination → ARP for the gateway |
| 5 | c | Trunks carry many VLANs |
| 6 | b | 12 bits → 4094 usable |
| 7 | b | TTL 0 = drop + ICMP Time Exceeded |
| 8 | c | DV uses hops |
| 9 | b | OSPF |
| 10 | b | Source port |
| 11 | c | Hop Limit |
| 12 | a | Drop leading zeros, one `::` |
| 13 | a | /27 block 32: 64–95 |
| 14 | c | DNS = UDP 53 |
| 15 | c | Client IP, client port, server IP, server port |
| 16 | c | SYN, ACK |
| 17 | b | Buffer full |
| 18 | c | 0.0.0.0 — no IP yet |
| 19 | c | T2 = 87.5% |
| 20 | b | Referral = iterative |
| 21 | d | CNAME |
| 22 | b | Host |
| 23 | c | Forbidden |
| 24 | c | GETs are bookmarkable |
| 25 | b | Key exchange |
| 26 | c | Symmetric session key |
</details>

### B. Short Answer (2–3 pts each)

**27.** Define *encapsulation* and explain the role of headers.

**28.** Why do networks need both MAC and IP addresses?

**29.** Explain how ARP spoofing enables a man-in-the-middle attack.

**30.** Why must traffic between two VLANs go through a router?

**31.** Give two differences between distance vector and link-state routing.

**32.** Why can't an outside host start a connection to a host behind IP masquerading?

**33.** List three ways the IPv6 header differs from IPv4.

**34.** Explain why TCP sequence numbers count bytes instead of packets.

**35.** Explain the difference between DHCP renewal and rebinding.

**36.** An admin is moving a website to a new IP next week. What should they do with the DNS TTL now, and why?

**37.** Explain why TLS uses both asymmetric and symmetric cryptography.

<details>
<summary>▶ Model Answers — Short Answer</summary>

**27.** Encapsulation is each layer adding its own header (and sometimes trailer) to the data from the layer above. Each header carries the information that layer's peer on the receiving side needs (addresses, ports, sequence numbers, type fields), and is removed by that layer at the destination.

**28.** MACs handle local, hop-by-hop delivery on one link (changing at every router); IPs identify the final destination across networks (staying the same end to end). Each IP hop still needs a Layer 2 delivery, so both are needed — and ARP links them.

**29.** ARP has no authentication and hosts accept unsolicited replies. An attacker sends fake ARP replies saying "the gateway's IP is at my MAC" (and tells the gateway "the victim's IP is at my MAC"). Both send their traffic to the attacker, who reads/modifies it and forwards it on.

**30.** Each VLAN is a separate broadcast domain and IP subnet. Moving traffic between subnets is a Layer 3 function, so it requires a router or Layer 3 switch.

**31.** (Any two) DV sends its full table periodically; LS sends updates only on change (plus hellos). DV uses hop count; LS uses bandwidth-based cost. DV only knows what neighbors report; LS builds a full map. DV is slow to converge/noisy; LS converges fast and scales.

**32.** The NAT router only creates a translation-table entry when an inside host sends traffic out. An unsolicited inbound packet has no matching entry, so the router can't know which private host to forward it to.

**33.** (Any three) Fixed 40-byte header; 128-bit addresses; no header checksum; no fragmentation fields (moved to extension header); no options (extension headers via Next Header); Hop Limit instead of TTL; Flow Label added.

**34.** Segments can be split, combined, lost, retransmitted or arrive out of order. Counting bytes lets the receiver place every byte in the right position and acknowledge exactly how much contiguous data it has.

**35.** Renewal (T1, 50%): client **unicasts** a DHCPREQUEST to its original server. Rebinding (T2, 87.5%): if the original server didn't respond, client **broadcasts** a DHCPREQUEST to any DHCP server to keep its IP.

**36.** Lower the TTL now so cached copies of the old record expire quickly; after the move, the new IP propagates fast. Raise it again afterward to reduce query load.

**37.** Asymmetric solves key exchange (no shared secret needed in advance) and, with certificates, authenticates the server — but it's slow. Symmetric is fast but needs a shared key. So TLS uses asymmetric to safely establish a symmetric session key, then symmetric for the data.
</details>

### C. 🧮 Math Drills (Part 1 style)

> These combine "network numbers." Know the numbers cold and the arithmetic is easy.

**38.** IPv4 IHL field = 6. How many bytes is the header? How many bytes of options?

**39.** An IPv4 packet has Total Length 1500, IHL 5, and TCP Data Offset 8. How many bytes of application data?

**40.** A UDP datagram has Length = 120. How many bytes of data?

**41.** A packet arrives with TTL 117. It was most likely sent by a Windows host. How many routers did it cross?

**42.** A Linux host's packet arrives with TTL 52. How many hops?

**43.** What is (DNS port + DHCP server port + DHCP client port)?

**44.** HTTPS port − HTTP port = ?

**45.** (404 − 304) × 2 + 200 = ? What status code is that, and what does it mean?

**46.** How many bytes is an Ethernet frame header + IPv4 header (no options) + TCP header (no options)?

**47.** How many usable VLAN IDs does 802.1Q support? Show the math.

**48.** How many bits is an IPv6 header? An IPv4 minimum header? What's the ratio?

**49.** A TCP segment arrives with SEQ 4,000 and 1,200 bytes of data. What ACK number will the receiver send?

**50.** DHCP lease = 16 hours. When are T1 and T2?

**51.** How many /26 subnets fit in a /24? How many usable hosts total across all of them?

**52.** A client's TCP window drops from 65,535 to 62,215. How many bytes did the window shrink?

**53.** Ports are 16 bits. How many total port numbers exist? How many are "well-known"?

**54.** What's the size of an ARP packet in bits?

**55.** Add the number of bytes in a MAC address, an IPv4 address, and an IPv6 address.

<details>
<summary>▶ Answer Key — Math</summary>

| # | Answer | Work |
|---|---|---|
| 38 | **24 bytes; 4 bytes of options** | 6 × 4 = 24; 24 − 20 = 4 |
| 39 | **1448** | 1500 − 20 (IP) − 32 (TCP: 8×4) |
| 40 | **112** | 120 − 8 |
| 41 | **11** | 128 − 117 |
| 42 | **12** | 64 − 52 |
| 43 | **188** | 53 + 67 + 68 |
| 44 | **363** | 443 − 80 |
| 45 | **400 → Bad Request** | 100 × 2 + 200 |
| 46 | **54 bytes** | 14 + 20 + 20 |
| 47 | **4,094** | 2¹² = 4096 − 2 reserved (0x000, 0xFFF) |
| 48 | **320 bits vs 160 bits → 2:1** | 40×8, 20×8 |
| 49 | **5,200** | 4000 + 1200 |
| 50 | **T1 = 8 h, T2 = 14 h** | 50%, 87.5% |
| 51 | **4 subnets; 248 usable** | 4 × 62 |
| 52 | **3,320** | 65,535 − 62,215 |
| 53 | **65,536 total; 1,024 well-known (0–1023)** | 2¹⁶ |
| 54 | **224 bits** | 28 × 8 |
| 55 | **26 bytes** | 6 + 4 + 16 |
</details>

---

## 🧪 Practice Test — Part 2

### Scenario Decisions — "Would you use A or B?"

<details>
<summary><b>S1.</b> A company is building a VoIP phone system. TCP or UDP?</summary>

**UDP.** Real-time voice — a late retransmitted packet is useless and causes stutter. Performance > completeness.
</details>

<details>
<summary><b>S2.</b> Transferring payroll files to the bank. TCP or UDP?</summary>

**TCP** (and encrypted, e.g., SFTP/HTTPS). Every byte must arrive, in order.
</details>

<details>
<summary><b>S3.</b> Small lab with 3 routers and simple equal links, admin wants quick setup. RIPv2 or OSPF?</summary>

**RIPv2** (or even static routes). Easy to configure, fine for small simple networks.
</details>

<details>
<summary><b>S4.</b> Enterprise with 40 routers and a mix of 100 Mbps and 10 Gbps links. RIPv2 or OSPF?</summary>

**OSPF.** Scales, converges fast, and uses bandwidth-based cost so it prefers the 10 Gbps links. RIP would pick the fewest hops even over slow links.
</details>

<details>
<summary><b>S5.</b> Two branch offices connected by one link that never changes. Static or dynamic routing?</summary>

**Static.** Simple, predictable, no overhead, nothing to adapt to.
</details>

<details>
<summary><b>S6.</b> A login form. GET or POST?</summary>

**POST** — keeps credentials out of the URL, history, bookmarks, and caches — **and serve it over HTTPS**, because POST alone is still readable in a capture.
</details>

<details>
<summary><b>S7.</b> A search page where users want to bookmark/share results. GET or POST?</summary>

**GET** — the query string goes in the URL, so it can be bookmarked and shared.
</details>

<details>
<summary><b>S8.</b> Marketing and Accounting share the same floor and the same switches, but must be on separate networks. Solution?</summary>

**VLANs** — one VLAN (and subnet) per department, access ports for PCs, trunks between switches, and a router (router-on-a-stick) or L3 switch for inter-VLAN routing.
</details>

<details>
<summary><b>S9.</b> Port connecting a switch to a printer. Access or trunk?</summary>

**Access** — end device, one VLAN.
</details>

<details>
<summary><b>S10.</b> 2,000 student laptops need Internet, but the school has only 6 public IPs. Solution?</summary>

**PAT (NAT overload)** — all laptops share one (or a few) public IPs, tracked by source port.
</details>

<details>
<summary><b>S11.</b> A web server on the private network must be reachable from the Internet. Will plain masquerading/PAT work?</summary>

**No.** Masquerading only works for inside-initiated connections. Use **static NAT / port forwarding** or give the server a public IP.
</details>

<details>
<summary><b>S12.</b> DHCP lease for a coffee shop's guest Wi-Fi vs a computer lab?</summary>

Coffee shop: **short (minutes–an hour)** — high turnover, avoid running out of addresses. Lab: **long (hours–days)** — static machines, fewer broadcasts.
</details>

<details>
<summary><b>S13.</b> Encrypting a 4 GB backup for transfer: symmetric or asymmetric?</summary>

**Symmetric** for the data (fast). Use asymmetric only to securely exchange the symmetric key.
</details>

<details>
<summary><b>S14.</b> DNS record type to direct email for champlain.edu? To make www point to a cloud host name?</summary>

**MX** for email. **CNAME** for www → canonical cloud hostname.
</details>

<details>
<summary><b>S15.</b> You need 6 subnets of up to 25 hosts each from 192.168.5.0/24. Which prefix?</summary>

**/27** — 30 usable each, and 8 of them fit in a /24 (enough for 6).
</details>

<details>
<summary><b>S16.</b> A DHCP server sits in the server VLAN. Clients in VLAN 20 aren't getting addresses. Fix?</summary>

DHCP Discover is a **broadcast**, which **doesn't cross routers**. Add `ip helper-address <DHCP server IP>` on the VLAN 20 router subinterface (DHCP relay).
</details>

<details>
<summary><b>S17.</b> IPv6: Champlain has 2620:E4:C000::/48. What prefix length should a lab subnet get, and what would subnet #26 (decimal) be?</summary>

**/64**. 26 decimal = **0x1A** → `2620:e4:c000:1a::/64`.
</details>

### 🦈 Capture Investigation Drills

**C1 — ARP.** You see:
```
1  Dell_ca:2a:e6  → Broadcast      ARP  Who has 192.168.1.1? Tell 192.168.1.50
2  Cisco_11:22:33 → Dell_ca:2a:e6  ARP  192.168.1.1 is at 00:1a:2b:11:22:33
3  192.168.1.50   → 142.250.80.46  ICMP Echo (ping) request
```
<details>
<summary>Questions & answers</summary>

- **Why ARP for .1 instead of 142.250.80.46?** The destination is remote, so the host sends to its **default gateway** (192.168.1.1).
- **What's the vendor of the requester?** Dell (OUI).
- **Destination MAC of packet 3?** `00:1a:2b:11:22:33` (the router). Destination IP = 142.250.80.46.
- **Opcodes?** Packet 1 = 1 (request), packet 2 = 2 (reply).
- **Will packet 1 and 2 repeat for the next ping?** No — the binding is now cached.
</details>

**C2 — ARP spoofing.** You see:
```
10  aa:aa:aa:aa:aa:aa → Broadcast  ARP  192.168.1.1 is at aa:aa:aa:aa:aa:aa
11  aa:aa:aa:aa:aa:aa → Broadcast  ARP  192.168.1.1 is at aa:aa:aa:aa:aa:aa
...  (repeats every 2 seconds)
Earlier: 192.168.1.1 is at 00:1a:2b:11:22:33
```
<details>
<summary>What's happening?</summary>

**ARP spoofing/poisoning.** Unsolicited (gratuitous) replies claiming the gateway's IP maps to a **different MAC** than before. Hosts will send gateway traffic to the attacker → MITM. Wireshark would flag "duplicate use of 192.168.1.1 detected." Repeating keeps caches poisoned before they time out.
</details>

**C3 — DHCP.** You see four packets:
```
1  0.0.0.0       → 255.255.255.255  DHCP Discover  Transaction ID 0x3903f326
2  192.168.0.1   → 192.168.0.10     DHCP Offer     Transaction ID 0x3903f326
3  0.0.0.0       → 255.255.255.255  DHCP Request   Transaction ID 0x3903f326
4  192.168.0.1   → 192.168.0.10     DHCP ACK       Transaction ID 0x3903f326
   Your IP: 192.168.0.10  Lease: 86400 s  Router: 192.168.0.1  DNS: 192.168.0.1
```
<details>
<summary>Questions & answers</summary>

- **Ports?** Client 68 → server 67 (and back).
- **What IP did the client get, and in which field?** 192.168.0.10, in **Your IP Address (yiaddr)**.
- **Why are the request's src/dst 0.0.0.0 → 255.255.255.255?** The client hasn't officially got its IP until the ACK; broadcasting also tells other DHCP servers their offers weren't chosen.
- **Lease length?** 86,400 s = **24 h** → T1 = **12 h**, T2 = **21 h**.
- **What ties all four together?** Same **Transaction ID**.
- **Option 53 values?** 1, 2, 3, 5.
</details>

**C4 — DNS.**
```
Query:    ID 0x1a2b  Flags: standard query, RD=1   Questions: 1   wireshark.org  Type A
Response: ID 0x1a2b  Flags: QR=1, RD=1, RA=1, AA=0  Answers: 1   wireshark.org  A  <IP>  TTL 300
```
<details>
<summary>Questions & answers</summary>

- **Transport/port?** UDP, server port 53, client ephemeral.
- **How do you know they match?** Same ID 0x1a2b.
- **Recursive?** Yes — client asked (RD=1) and server supports it (RA=1).
- **Authoritative?** No (AA=0) — local server got it from another server or its cache.
- **How long can it be cached?** 300 s = **5 minutes**.
</details>

**C5 — TCP handshake & window.**
```
1  10.0.0.5:51544 → 93.184.216.34:80   [SYN]      Seq=0        Win=65535
2  93.184.216.34:80 → 10.0.0.5:51544   [SYN, ACK] Seq=0 Ack=1  Win=5840
3  10.0.0.5:51544 → 93.184.216.34:80   [ACK]      Seq=1 Ack=1  Win=65535
4  10.0.0.5:51544 → 93.184.216.34:80   [PSH, ACK] Seq=1 Ack=1  Len=420  (GET /)
5  93.184.216.34:80 → 10.0.0.5:51544   [ACK]      Seq=1 Ack=???
...
40 10.0.0.5:51544 → 93.184.216.34:80   [ACK] Win=0           [TCP ZeroWindow]
41 10.0.0.5:51544 → 93.184.216.34:80   [ACK] Win=32768       [TCP Window Update]
```
<details>
<summary>Questions & answers</summary>

- **Client socket? Server socket?** 10.0.0.5:51544 and 93.184.216.34:80.
- **Ack in packet 5?** **421** (1 + 420).
- **Why does the server advertise a smaller window?** It mostly sends; the client mostly receives so it has a big buffer.
- **Packet 40?** Client's receive buffer filled — server must stop sending. **Client-side** performance issue.
- **Packet 41?** Client freed space; flow resumes.
- **Application protocol?** HTTP (port 80, GET).
</details>

**C6 — HTTP vs HTTPS.**
<details>
<summary>In a capture, what can you see for HTTP vs HTTPS?</summary>

- **HTTP:** everything — request line, Host, cookies, POST body (including passwords), response code, HTML.
- **HTTPS:** IPs, ports (443), TCP handshake, TLS ClientHello/ServerHello, the **certificate** (in TLS 1.2; encrypted in TLS 1.3), then only "Application Data." No URLs paths, headers, or bodies.
</details>

### 🔧 Packet Tracer Build Drills

**B1 — Two VLANs, one switch, router-on-a-stick.**
VLAN 10 = 192.168.10.0/24, VLAN 20 = 192.168.20.0/24. PCs in each. Make them ping each other.

<details>
<summary>▶ Solution outline</summary>

1. Switch: create VLAN 10, 20. PC ports → `switchport mode access` + `switchport access vlan X`. Router-facing port → `switchport mode trunk`.
2. Router: `int g0/0` → `no shut`. Subinterfaces `g0/0.10` / `g0/0.20` with `encapsulation dot1Q 10/20` and IPs `.1`.
3. PCs: IP in their subnet, gateway = `192.168.X.1`.
4. Verify: `show vlan brief`, `show interfaces trunk`, ping across. First ping may time out (ARP!).
</details>

**B2 — Add DHCP.** Make the router hand out addresses to both VLANs, excluding .1–.10.
<details>
<summary>▶ Solution outline</summary>

Two pools (`ip dhcp pool V10` / `V20`) with `network`, `default-router`, `dns-server`; `ip dhcp excluded-address 192.168.10.1 192.168.10.10` (and for .20). Set PCs to DHCP. Verify with `show ip dhcp binding` and `ipconfig /all` (lease shows). In simulation mode, watch DORA.
</details>

**B3 — Two routers + RIPv2 (or OSPF).** R1 LAN 192.168.1.0/24, R2 LAN 192.168.2.0/24, link 10.0.0.0/30.
<details>
<summary>▶ Solution outline</summary>

R1 g0/1 `10.0.0.1/30`, R2 g0/1 `10.0.0.2/30`. On each: `router rip` / `version 2` / `no auto-summary` / `network` for its LAN and `10.0.0.0`. Verify `show ip route` shows `R` routes. OSPF version: `router ospf 1` / `network 192.168.1.0 0.0.0.255 area 0` / `network 10.0.0.0 0.0.0.3 area 0` → `O` routes.
</details>

**B4 — PAT to the "Internet."** Inside 192.168.1.0/24, outside interface 203.0.113.2.
<details>
<summary>▶ Solution outline</summary>

ACL permitting inside network; `ip nat inside` on LAN interface, `ip nat outside` on WAN; `ip nat inside source list 1 interface g0/1 overload`. Ping/browse from inside, then `show ip nat translations` — see inside local:port ↔ inside global (203.0.113.2):port.
</details>

---

## ✅ Night-Before Checklist

Can you do each of these **without looking**?

- [ ] Recite OSI 1→7 and give a protocol + PDU for layers 2, 3, 4
- [ ] Explain encapsulation and the "next protocol" chain (EtherType → Protocol → Port)
- [ ] Draw the Ethernet header with byte sizes (6, 6, 2) and name the OUI
- [ ] Explain when a host ARPs for the destination vs the gateway
- [ ] List the 4 addresses in an ARP message and the size (28 bytes)
- [ ] Explain ARP caching and ARP/MAC spoofing + defenses
- [ ] Define VLAN, access vs trunk, native VLAN, 802.1Q fields (TPID 0x8100, 12-bit VID, 4094)
- [ ] Name IP's 3 functions and the key IPv4 header fields (IHL ×4, TTL, Protocol 1/6/17)
- [ ] Read a routing table; explain longest prefix match and the default route
- [ ] Compare RIP vs OSPF (metric, updates, convergence, scale)
- [ ] Explain NAT, masquerading, PAT, and why outsiders can't connect in
- [ ] Compress/expand IPv6; explain /48 + 16 + 64; list IPv6 vs IPv4 header differences
- [ ] Subnet any address in under 60 seconds with the VLSM table
- [ ] Define socket and socket pair; explain ephemeral ports
- [ ] Draw the UDP header (8 bytes) and the TCP flags
- [ ] Do the 3-way handshake + teardown with SEQ/ACK numbers
- [ ] Explain window size, sliding window, zero window, adaptive retransmission
- [ ] DORA with IPs/ports/MACs; T1 50% / T2 87.5%; option 53
- [ ] DNS hierarchy, record types, iterative vs recursive, RD/RA/AA, TTL trade-off
- [ ] Decode a URL, write a request/response, explain status code ranges, GET vs POST
- [ ] Symmetric vs asymmetric (pros/cons), certificates, TLS handshake in 4 steps
- [ ] Every port and number in the [cheat sheet](#-numbers-you-must-memorize)

**Good luck — you've got this. 🚀**
