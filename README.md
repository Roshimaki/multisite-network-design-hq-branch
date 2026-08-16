# SMB Multi-Site Network Design — HQ & Branch

A two-site enterprise network built in Cisco Packet Tracer, designed and documented as a portfolio project for entry-level network engineering / NOC roles. The network simulates a small business with a headquarters (HQ) and a remote branch office, connected over a WAN link, with redundant core switching, centralized services, and layered security.

## Table of Contents
- [Project Goals](#project-goals)
- [Design Philosophy](#design-philosophy)
- [Topology](#topology)
- [IP Addressing Scheme](#ip-addressing-scheme)
- [VLAN Design](#vlan-design)
- [Redundancy: HSRP, EtherChannel, STP](#redundancy-hsrp-etherchannel-stp)
- [Routing: OSPF](#routing-ospf)
- [Services: DHCP, DNS, NTP, Syslog, SNMP](#services-dhcp-dns-ntp-syslog-snmp)
- [Security: SSH, ACLs](#security-ssh-acls)
- [NAT: Static & PAT](#nat-static--pat)
- [Scope Decisions](#scope-decisions)
- [Troubleshooting & Lessons Learned](#troubleshooting--lessons-learned)
- [Verification Output](#verification-output)
- [Device & Port Reference](#device--port-reference)

---

## Project Goals

This project was built to demonstrate practical, end-to-end network design and troubleshooting ability — not to maximize device count or topology complexity. The design intentionally targets a **NOC-analyst / network administrator** skillset: monitoring, alerting, and fast, methodical troubleshooting, backed by a network that is small enough to explain every design decision in it.

Every choice below was made deliberately, with the trade-off considered — not just because a feature was available to add.

## Design Philosophy

- **Scoped, not padded.** The network was kept to 2 sites and ~13 end devices rather than simulating a large enterprise, because device count doesn't add proof of skill — clean, defensible design decisions do.
- **Addressing sized for growth, not headcount.** The address plan (`10.10.0.0/16`) is sized as if HQ and Branch categories could each grow to 40–60 employees, even though the lab topology only populates a representative handful of end devices per VLAN to demonstrate DHCP, ACL, and routing behavior.
- **Use what's mastered; add only when a real need pulls it in.** Voice VLAN, wireless APs, and Frame Relay were all considered and deliberately excluded because they didn't serve the project's goals and weren't part of the core skill set being demonstrated. Dynamic NAT/PAT was added later specifically because the static-only NAT design surfaced a real gap.

---

## Topology

```mermaid
graph TB
    subgraph HQ["HQ Site"]
        Internet[["Internet Edge<br/>HQ-R1 — static NAT + PAT"]]
        Core1["HQ-CORE-SW1<br/>L3, HSRP Active: VLAN 10/20"]
        Core2["HQ-CORE-SW2<br/>L3, HSRP Active: VLAN 30/40"]
        Acc1["HQ-ACC-SW1<br/>VLAN 10, 20"]
        Acc2["HQ-ACC-SW2<br/>VLAN 30, 40"]
        Srv[("SERVER<br/>DHCP/DNS/NTP/Syslog")]

        Internet --> Core1
        Internet --> Core2
        Core1 <-->|EtherChannel LACP| Core2
        Acc1 --> Core1
        Acc1 --> Core2
        Acc2 --> Core1
        Acc2 --> Core2
        Srv --> Acc1
    end

    subgraph BR["Branch Site"]
        BranchRouter["BR-R2<br/>Router-on-a-Stick"]
        AccB["BRCH-ACC-SW1<br/>VLAN 10, 30"]
        BranchRouter --> AccB
    end

    Internet <-->|Serial WAN<br/>OSPF Area 0| BranchRouter
```

**Physical devices:** 2 core switches (multilayer, HSRP pair), 2 HQ access switches, 1 branch access switch, 1 HQ edge router (HQ-R1), 1 branch router (BR-R2), 1 services server, ~13 end devices (PCs) distributed across VLANs.

**Design note:** Branch is intentionally simpler than HQ — a single Layer 2 access switch with router-on-a-stick on BR-R2, rather than a redundant Layer 3 core. This mirrors a common real-world pattern where a small branch relies on a thinner local footprint and leans on HQ for centralized services (DHCP/DNS relayed across the WAN).

---

## IP Addressing Scheme

Base allocation: **`10.10.0.0/16`** — sized for growth, not current device count.

| Site | VLAN | Name | Subnet | Gateway (HSRP VIP) | DHCP Range |
|---|---|---|---|---|---|
| HQ | 10 | Management | 10.10.10.0/28 | 10.10.10.1 | .4–.14 (static-preferred) |
| HQ | 20 | Servers | 10.10.10.16/28 | 10.10.10.17 | Static only |
| HQ | 30 | Sales | 10.10.10.32/28 | 10.10.10.33 | .36–.46 |
| HQ | 40 | IT/Admin | 10.10.10.48/28 | 10.10.10.49 | .52–.62 |
| Branch | 10 | Management | 10.10.20.0/28 | 10.10.20.1 | Static-preferred |
| Branch | 30 | Users | 10.10.20.16/28 | 10.10.20.17 | .18–.30 |

**Transit links:**

| Link | Subnet | Endpoints |
|---|---|---|
| CORE1 ↔ HQ-R1 | 10.10.100.0/30 | CORE1 .1 / HQ-R1 .2 |
| CORE2 ↔ HQ-R1 | 10.10.100.4/30 | CORE2 .5 / HQ-R1 .6 |
| HQ-R1 ↔ BR-R2 (WAN, Serial) | 10.10.99.0/30 | HQ-R1 .1 (DCE) / BR-R2 .2 (DTE) |
| HQ-R1 ↔ ISP edge | 203.0.113.0/30 | HQ-R1 .1 (documentation range, RFC 5737) |

Server static IP: `10.10.10.20/28`, gateway `10.10.10.17`.

VLAN subnets all use `/28` masks (14 usable hosts) except a design note: same mask across VLANs because they were carved as equal-sized blocks from the HQ `/24`; different host ranges because each VLAN owns a distinct, non-overlapping slice.

---

## VLAN Design

| VLAN | Name | Devices |
|---|---|---|
| 10 | Management | Admin/network-engineer workstations, switch/router SVIs |
| 20 | Servers | DHCP/DNS/NTP/Syslog server (static-only, isolated) |
| 30 | Sales (HQ) / Users (Branch) | General staff workstations |
| 40 | IT/Admin | IT department staff workstations |

A **Guest VLAN** was originally planned but deliberately removed: the intended use case (guests connecting via personal phones) genuinely required wireless, and adding a scoped access point solely for one use case was judged out of scope for this project's skill focus. Rather than keep a Guest VLAN that couldn't fulfill its own use case wired-only, it was cut entirely.

**Port convention:** on every access switch, the highest-numbered ports (typically 23–24, or per-switch documented ports) are reserved for uplinks; all other ports are end-device access ports. This is standard practice so port role is predictable from the port number alone.

---

## Redundancy: HSRP, EtherChannel, STP

**HSRP** is configured on both core switches for every HQ VLAN SVI, split for load distribution rather than a single always-active switch:
- **CORE1** active (priority 150) for VLAN 10 and 20
- **CORE2** active (priority 150) for VLAN 30 and 40
- Both switches standby for the other's active VLANs, with `preempt` enabled so the higher-priority switch reclaims active status automatically after recovering from a failure.

**EtherChannel** bundles the two physical links between CORE1 and CORE2 into a single logical `Port-channel1`, using **LACP** (`channel-group ... mode active`) rather than Cisco-proprietary PAgP, since LACP is the vendor-neutral, industry-standard choice.

Every access switch has **two physical uplinks**, one to each core switch (a crossover mesh: SW1→CORE1 and SW1→CORE2; SW2→CORE1 and SW2→CORE2). This is not bundled as EtherChannel (EtherChannel only bundles multiple links *between the same two devices*) — redundancy here is handled by **Spanning Tree**, which selects one uplink as forwarding and holds the other in reserve, automatically failing over if the active path drops.

Both core-to-HQ-R1 links exist independently (not bundled) so that whichever core switch is currently HSRP-active for a given VLAN has a direct path to the edge router, avoiding unnecessary extra hops.

---

## Routing: OSPF

Single-area OSPF (**Area 0**) runs across HQ-R1, both core switches, and BR-R2 — every device in the routing domain, HQ and Branch alike, in one flat area given the topology's small size (multi-area would add complexity with no benefit here).

Advertised networks include every VLAN subnet, both core-to-HQ-R1 transit links, and the HQ-R1–BR-R2 WAN link. Once converged, every subnet in the topology is reachable from every other subnet, and the design tolerates the loss of any single core switch, access-to-core link, or core-to-HQ-R1 link without losing connectivity.

The WAN link between HQ-R1 and BR-R2 uses a **serial DCE/DTE connection** (HQ-R1 = DCE, sets `clock rate`; BR-R2 = DTE) — a deliberately legacy choice reflecting how CCNA material teaches WAN fundamentals (clocking, synchronous communication) that Ethernet-based WAN handoffs abstract away. Real-world WANs today are far more commonly Ethernet, MPLS, or VPN-based; serial was retained here specifically for its teaching value.

An earlier iteration used a Cloud-PT device in Frame Relay mode to represent the WAN link; this was removed in favor of a direct serial cable, since Frame Relay was outside project scope and added no value for a single point-to-point link.

---

## Services: DHCP, DNS, NTP, Syslog, SNMP

All core services are centralized on a single **SERVER** (`10.10.10.20`) in the Servers VLAN — a deliberate "thin branch, centralized services" pattern.

**DHCP** — one pool per dynamic VLAN, each pointing its gateway at the relevant HSRP virtual IP (never a real switch interface address, so the lease survives a core failover):

| Pool | Gateway | Range |
|---|---|---|
| VLAN10_MGMT | 10.10.10.1 | .4–.14 |
| VLAN30_SALES | 10.10.10.33 | .36–.46 |
| VLAN40_ITADMIN | 10.10.10.49 | .52–.62 |
| VLAN30_BRCH_USERS | 10.10.20.17 | .18–.30 |

Branch DHCP relies on `ip helper-address` (configured on BR-R2's subinterfaces) relaying broadcasts across the WAN to the HQ server, rather than a dedicated local branch server — consistent with the "thin branch" design.

Management-tier devices (network-engineer workstations, admin PCs) are **statically addressed** rather than DHCP-leased, since predictable addressing matters more for infrastructure-management devices than convenience, and management shouldn't depend on DHCP/relay chains being healthy to get an address in the first place.

**DNS** runs on the same server, with at least one working A record (`server.hq.local` → `10.10.10.20`) demonstrating the resolution mechanism; every DHCP pool points clients at this server for name resolution.

**NTP** — the server acts as the time source; every router and switch is configured as an NTP client (`ntp server 10.10.10.20`), so that syslog timestamps are trustworthy and comparable across every device in the topology — a prerequisite treated as a hard dependency for syslog, not an optional nice-to-have.

**Syslog** — every device is configured to send log messages to the server (`logging host 10.10.10.20`, informational severity level), giving a single, time-consistent view of network events across both sites — the core observability mechanism for this project's NOC-monitoring story.

**SNMP** — read-only community strings are configured on every device for polling by a Network Management Station. Read-write (RW) community strings were deliberately **not** configured: SNMPv2c community strings are transmitted in plaintext, making RW access a real security exposure with no benefit to a monitoring-focused design — config changes should go through authenticated SSH sessions, not broad, easily-overlooked SNMP write access.

> Packet Tracer's simplified IOS on the switches and routers used here only supports the `snmp-server community` command — trap-type scoping (`snmp-server enable traps`) and NMS host configuration (`snmp-server host`) are not available in this simulated environment. In production, these would be configured to push proactive alerts for link-state, OSPF, and HSRP events to a real NMS, complementing the polling-based visibility demonstrated here.

---

## Security: SSH, ACLs

**SSH** replaces Telnet on every router and switch (7 devices total — every managed device is a potential administrative attack surface, not just the routers):
- Domain name set, RSA keys generated
- Local `admin` account, privilege level 15, strong shared secret
- VTY lines restricted to `transport input ssh` with `login local`
- `exec-timeout` set to automatically close idle sessions

A shared local credential was used across devices for lab scope. In production this would be replaced by centralized AAA (TACACS+/RADIUS), so each admin authenticates with individual, centrally-managed credentials rather than one password living on seven devices.

On the access-layer switches, `username admin privilege 15 secret ...` was accepted by the CLI (`?` confirmed `privilege` as a valid keyword) but did not persist in the running-config — a Packet Tracer IOS-version quirk (confirmed on IOS 15.0), not a syntax error. Worked around by applying `privilege level 15` directly on the VTY lines instead, which achieves the same functional result (SSH login lands directly in privileged EXEC) and is itself a legitimate, standard IOS technique — not merely a workaround for the simulator's limitation.

Since access switches are Layer 2-only, each was given a management-purpose VLAN 10 SVI (with `ip default-gateway`, since they have no routing table) purely so they have an address to be reached and administered on.

**ACLs (extended)** are applied at every point where a Layer-3 routing decision is made — the core switch VLAN SVIs, HQ-R1, and BR-R2 — never on Layer-2-only access switches, since there's no routing decision there for an ACL to filter. Extended ACLs (not standard) were required throughout, since the design needed to permit specific *services* (e.g., DNS) between VLANs while denying everything else — a distinction only extended ACLs can express.

Applied, following the principle of filtering as close to the traffic's source as possible:
- **Sales (VLAN 30) → Servers:** DNS only permitted; all other cross-VLAN traffic denied
- **IT/Admin (VLAN 40) → Servers:** DNS only permitted; all other cross-VLAN traffic denied
- **Branch Users → HQ:** DNS to the server permitted; Management and IT/Admin VLANs explicitly denied
- **HQ-R1 WAN-facing interface:** anti-spoofing only — permits traffic genuinely sourced from Branch's real address space, denies everything else. An earlier version also tried to re-block Management-VLAN traffic at this hop and was removed after realizing it would have silently broken legitimate Management-initiated traffic to Branch (see Lessons Learned).

Each ACL applied on the core switches is configured **identically on both CORE1 and CORE2**, matching the same failover logic used for `ip helper-address` — since HSRP means either switch could be actively routing a given VLAN at any moment, security policy can't only exist on whichever one happens to be active today.

---

## NAT: Static & PAT

HQ-R1's edge interface (`GigabitEthernet0/2`, `203.0.113.1/30`) is configured as the internet-facing (`ip nat outside`) boundary; both HQ-facing interfaces are `ip nat inside`.

- **Static NAT** maps the server permanently: `10.10.10.20 ↔ 203.0.113.20`. This is required specifically because the server needs to be *findable* from outside at a predictable, unchanging address (e.g., for SSH) — something PAT's dynamic, port-based mappings cannot provide.
- **PAT (NAT overload)** covers every other internal host (`10.10.0.0/16`), sharing HQ-R1's single outside address (`203.0.113.1`), differentiated by port. This is the correct tool for hosts that only ever need to *initiate* outbound connections and never need to be reached from outside.

`203.0.113.0/24` is IANA-reserved documentation address space (RFC 5737), used deliberately instead of an arbitrary number to avoid ever simulating traffic toward a real internet address.

**Scope note:** HQ-R1's outside interface is configured but not cabled to a simulated ISP device. Building a placeholder "ISP router" was considered and deliberately skipped — it would only demonstrate the ability to wire two Packet Tracer devices together, not any additional NAT or routing skill. The static NAT mapping is verifiable via `show ip nat translations` (entries for static mappings persist without live traffic); the PAT configuration is syntactically complete and correct, and would populate translation entries identically given a live outside peer.

---

## Scope Decisions

Documented here as a single reference — each decision below was made deliberately, weighing what it would prove against what it would cost:

| Considered | Decision | Why |
|---|---|---|
| Enterprise-scale, many sites | 2 sites (HQ + Branch) | More sites tells the same design story more slowly, with more addressing and cabling to manage for no added proof of skill; a smaller topology keeps every design decision clear and deliberate |
| Dual-ISP WAN redundancy | Single ISP | Requires BGP, outside stated skill scope; HSRP + EtherChannel already demonstrates redundancy competency |
| Dedicated firewall (ASA) | ACLs as the security boundary | ACLs are a mastered skill and a genuinely common pattern for smaller/branch networks; ASA config was new material outside scope |
| Wireless APs | Wired-only | Wireless (WLC, SSIDs) was explicitly out of scope; the one use case that seemed to need it (Guest VLAN for phones) was solved by removing Guest entirely rather than adding a new domain for one edge case |
| Voice VLAN / IP phones | Not included | A small, learnable extension, but with no genuine driver pulling it into scope — added complexity without a story reason to justify it |
| Frame Relay (via Cloud-PT) | Removed, direct serial cable | Added an entire second WAN technology and protocol for a single point-to-point link that didn't need it |
| Simulated ISP router for NAT | Not built | Proves cabling, not NAT/routing skill; NAT config is complete and verifiable without it |

---

## Troubleshooting & Lessons Learned

A selection of real issues hit and resolved during the build — included because the debugging process is as much a demonstration of skill as the finished config:

- **EtherChannel stuck in `SD` (suspended):** `channel-group` auto-created `Port-channel1` with default (allow-all) VLAN settings, while the physical member ports had a restricted VLAN list — a "vlan mask is different" mismatch between the bundle interface and its members. Fixed by applying trunk config directly to `interface port-channel1` to match, then bouncing the member ports to force LACP renegotiation.
- **OSPF neighbor never formed:** a single-digit typo in a `network` statement (`10.10.10.100` instead of `10.10.100.0`) meant OSPF silently activated on zero interfaces — no error, just no adjacency. A reminder that OSPF's `network` command fails silently on a non-matching statement rather than raising an error.
- **DHCP requests failing across VLANs:** root cause was the **server's own IP configuration** — it had no default gateway set, so it could receive DHCP Discover packets relayed from other VLANs but had no way to route its Offer reply back out. This affected every VLAN relying on `ip helper-address`, not just one.
- **Repeated same OSPF Neighbor ID from one device across multiple lines:** this was expected behavior, not a bug — a device's OSPF Router ID identifies the whole device, not a specific link, so it correctly appears once per shared VLAN segment between the two core switches.
- **Branch PCs stopped getting DHCP leases after the WAN-edge ACL was added:** the `WAN_IN` ACL applied on HQ-R1's WAN-facing interface was, by default, blocking everything not explicitly permitted — including OSPF Hello packets from BR-R2. With OSPF unable to form its adjacency, HQ lost its routes to Branch's subnets, which silently broke DHCP relay along with everything else depending on that route. Fixed by explicitly permitting OSPF in the ACL:
  ```
  permit ospf host 10.10.99.2 any
  ```
  A good reminder that a security ACL and a routing protocol can conflict in a way that looks like a DHCP or connectivity bug on the surface, when the real cause is one layer down.
- **Per-user SSH privilege level silently not persisting on access switches:** `username admin privilege 15 secret ...` showed no error and `privilege` was confirmed as a valid keyword via `username admin ?`, yet `show running-config` repeatedly showed the account without the privilege level applied — even after retyping the command cleanly and trying a password without special characters. Rather than keep fighting a likely platform-specific IOS bug, the same outcome was achieved by setting `privilege level 15` on the VTY lines instead, which persisted correctly and produces the same login behavior. A reminder that a command accepting valid syntax doesn't guarantee it takes effect — verifying with `show running-config` (or here, actual login behavior) after every change is what caught this.

---

## Verification Output

Real CLI output captured from the running network, confirming key mechanisms actually work rather than just being configured.

**EtherChannel — CORE1 ↔ CORE2 bundle, LACP:**
```
HQ-CORE-SW2#show etherchannel summary
...
1      Po1(SU)           LACP   Gig1/0/23(P) Gig1/0/24(P)
```
`Po1(SU)` confirms the bundle is up and in use; both member ports show `(P)` — actively in the port-channel, not suspended or standalone.

**OSPF-converged routing table, HQ-CORE-SW2:**
```
HQ-CORE-SW2#show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 14 subnets, 3 masks
C       10.10.10.0/28 is directly connected, Vlan10
L       10.10.10.3/32 is directly connected, Vlan10
C       10.10.10.16/28 is directly connected, Vlan20
L       10.10.10.19/32 is directly connected, Vlan20
C       10.10.10.32/28 is directly connected, Vlan30
L       10.10.10.35/32 is directly connected, Vlan30
C       10.10.10.48/28 is directly connected, Vlan40
L       10.10.10.51/32 is directly connected, Vlan40
O       10.10.20.0/28 [110/1564] via 10.10.100.6, 00:06:00, GigabitEthernet1/0/20
O       10.10.20.16/28 [110/1564] via 10.10.100.6, 00:06:00, GigabitEthernet1/0/20
O       10.10.99.0/30 [110/1563] via 10.10.100.6, 00:06:00, GigabitEthernet1/0/20
O       10.10.100.0/30 [110/2] via 10.10.10.2, 00:05:50, Vlan10
                       [110/2] via 10.10.10.18, 00:05:50, Vlan20
                       [110/2] via 10.10.10.34, 00:05:50, Vlan30
                       [110/2] via 10.10.10.50, 00:05:50, Vlan40
                       [110/2] via 10.10.100.6, 00:05:50, GigabitEthernet1/0/20
C       10.10.100.4/30 is directly connected, GigabitEthernet1/0/20
L       10.10.100.5/32 is directly connected, GigabitEthernet1/0/20
```
Both Branch subnets (`10.10.20.0/28`, `10.10.20.16/28`) and the WAN transit link are learned via OSPF, confirming full convergence across both sites. Notably, `10.10.100.0/30` (CORE1's link to HQ-R1) is reachable via **five equal-cost paths** — through each of the four shared VLAN SVIs between the two core switches, plus the direct link to HQ-R1 — concrete evidence of the redundant crossover mesh design: no single link or VLAN failure isolates this route.

---

## Device & Port Reference

| Device | Role | Model (Packet Tracer) |
|---|---|---|
| HQ-R1 | HQ edge router — WAN, internet edge, static NAT/PAT | 1941 / 2911 (with WIC-2T) |
| BR-R2 | Branch router — router-on-a-stick, WAN | 1941 / 2911 (with WIC-2T) |
| HQ-CORE-SW1 / SW2 | Redundant Layer 3 core, HSRP + EtherChannel | 3560/3650-class multilayer switch |
| HQ-ACC-SW1 / SW2 | HQ access layer | 2960-class switch |
| BRCH-ACC-SW1 | Branch access layer | 2960-class switch |
| SERVER | DHCP, DNS, NTP, Syslog | Generic Server-PT |

---

*Built in Cisco Packet Tracer as a self-directed portfolio project targeting entry-level network engineering and NOC roles.*
