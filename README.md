# MPLS L3VPN with Shared Services (GNS3 Lab)

A provider-customer MPLS Layer 3 VPN built in GNS3, where each customer reaches its own dedicated server through a central provider router while staying isolated from the other customer.

## Contents
1. [Overview](#1-overview)
2. [Topology](#2-topology)
3. [Design](#3-design)
4. [Packet walk](#4-packet-walk)
5. [Problem and fix](#5-problem-and-fix)
6. [Verification](#6-verification)
7. [Known limitations](#7-known-limitations)
8. [Reproduce it](#8-reproduce-it)
9. [What I learned](#9-what-i-learned)

---

## 1. Overview

**Goal:** Give each customer connectivity between its own branches and to its own dedicated server, while keeping the two customers fully isolated from each other.

**Environment:**
- Emulator: GNS3
- IOS: PE1 and PE2 on c7200, P / CEs / servers on c3725

**Scope:** 10 routers total (3 provider, 4 customer edge, 3 server side).

---

## 2. Topology

![Topology](images/01-topology.png)

| Device | Role | Loopback | Links |
|--------|------|----------|-------|
| P | Provider | Loopback2 | F0/0 → SRVR-R, F0/1 → PE1, F2/0 → PE2 |
| PE1 | Provider Edge | Loopback1 | F0/0 → P, F2/0 → CE-B-1, E3/0 → CE-A-1 |
| PE2 | Provider Edge | Loopback3 | F0/0 → P, F2/0 → CE-B-2, E3/0 → CE-A-2 |
| CE-A-1 | Customer A site 1 | Loopback4 | F0/0 → PE1 |
| CE-A-2 | Customer A site 2 | Loopback5 | F0/0 → PE2 |
| CE-B-1 | Customer B site 1 | Loopback6 | F0/0 → PE1 |
| CE-B-2 | Customer B site 2 | Loopback7 | F0/0 → PE2 |
| SRVR-R | Server Farm Router | n/a | F0/0 → P |
| SRVR1 / SRVR2 | SRVR1 → CE-A, SRVR2 → CE-B | n/a | F0/0 → SRVR-R |

**Link subnets**

| Link | Subnet | Address | Routing |
|------|--------|---------|---------|
| P to PE1 | 192.168.12.0/24 | .1 → PE1, .2 → P | OSPF 1 AREA 0, MPLS LDP |
| P to PE2 | 192.168.23.0/24 | .3 → PE2, .2 → P | OSPF 1 AREA 0, MPLS LDP |
| P to SRVR-R | 192.168.28.0/24 | .2 → P, .8 → SRVR-R | STATIC |
| PE1 to CE-A-1 | 192.168.14.0/24 | .1 → PE1, .4 → CE-A-1 | EIGRP VRF ca → PE1, EIGRP 100 → CE-A-1 |
| PE1 to CE-B-1 | 192.168.16.0/24 | .1 → PE1, .6 → CE-B-1 | STATIC VRF cb → PE1, STATIC → CE-B-1 |
| PE2 to CE-A-2 | 192.168.35.0/24 | .3 → PE2, .5 → CE-A-2 | EIGRP VRF ca → PE2, EIGRP 100 → CE-A-2 |
| PE2 to CE-B-2 | 192.168.37.0/24 | .3 → PE2, .7 → CE-B-2 | STATIC VRF cb → PE2, STATIC → CE-B-2 |

---

## 3. Design

### 3.1 Core (the "underlay")
- **IGP:** OSPF 1 area 0 on P, PE1 and PE2. Purpose: make the core loopbacks (1.1.1.1, 2.2.2.2, 3.3.3.3) reachable between core routers.
- **Label distribution:** MPLS LDP on the core interfaces F0/0, F2/0, F0/1. Purpose: hand out transport labels for those loopbacks.
- **LDP router-id:** forced to the loopback on every core router (`force`), because by default LDP picks the highest loopback and the ID could change if an interface is added.

### 3.2 VPN signalling (the "overlay")
- **BGP:** AS 100, iBGP sessions between PE1, PE2 and P (a full mesh of 3 routers), sourced from the loopbacks because a loopback never goes down when a single link fails, and it is reachable through the IGP over any path.
- **Address family:** vpnv4 is used instead of plain IPv4 because several customers' routes share one BGP session. The RD keeps overlapping prefixes unique, the RT tells the receiving PE which VRF should import each route, and BGP attaches the VPN label used to deliver the packet.
- **`send-community both`:** needed because the route-target is an extended community. Without it the PE would send routes without the RT and the receiving PE wouldn't know which VRF to import them into.

### 3.3 VRFs

| Customer | VRF | RD | RT export | RT import | Sites |
|----------|-----|----|-----------|-----------|-------|
| A | ca | 100:1 | 100:1 | 100:1 | PE1, PE2 |
| B | cb | 200:1 | 200:1 | 200:1 | PE1, PE2 |

- **What the RD does:** makes a prefix unique inside BGP, so overlapping customer prefixes (e.g. `100:1:10.1.1.0/24` vs `200:1:10.1.1.0/24`) don't collide. It does not control who receives the route.
- **What the RT does:** controls which VRFs import a route. It tags routes on export and tells the receiving PE which VRF should accept them on import.
- **Why both are needed:** the RD is about uniqueness, the RT is about policy. Many customers share the same BGP sessions, so the routes must be both distinguishable and steered to the right VRF.

### 3.4 PE-CE routing
- **Customer A:** EIGRP 100 between PE and CE. Routes cross the MPLS core via BGP/EIGRP redistribution in both directions.
- **Customer B:** Static routing. The PE has VRF static routes to the CE loopback and the CE has a default route to the PE.
- **Extranet filter on Customer A's PEs (`map45`):** it only lets selected routes into EIGRP. On PE1 it permits 5.5.5.5/32 and 10.1.1.0/24, on PE2 it permits 4.4.4.4/32 and 10.1.1.0/24. That is why each Customer A CE sees only the other A site and SRVR1, and never learns a route to 20.1.1.0/24.

### 3.5 Shared services
Both servers sit behind SRVR-R, which connects to P on one link (static routing).

- **Forward path:** P holds static routes inside each VRF pointing at SRVR-R with the `global` keyword. The VRFs on P have no interfaces; the next hop 192.168.28.8 lives on P's F0/0, which is in the global routing table, so `global` tells IOS to resolve the next hop there. These routes are redistributed into BGP so the PEs learn them.
- **Return path:** server replies arrive on P as plain IP in the global routing table, which has no route to the customers. Policy routing on P's F0/0 matches the reply's source subnet and uses `set vrf ca` / `set vrf cb` to move it into the right VRF.

---

## 4. Packet walk

**CE-A-1 (4.4.4.4) to SRVR1 (10.1.1.1)**

1. CE-A-1 sends the packet to PE1 (its EIGRP next hop).
2. PE1 looks it up in the VRF ca routing table, finds P as the BGP next hop (2.2.2.2), and pushes VPN label 18. No outer label is needed because of PHP.
3. P receives it, looks up label 18 in its forwarding table, removes the label and sends plain IP out F0/0 (see `images/10-p-mpls-forwarding.png`).
4. SRVR-R has 10.1.1.0/24 connected and forwards it to SRVR1 (10.1.1.1).

**SRVR1 reply to CE-A-1**

1. SRVR1 sends to its default gateway 10.1.1.8 (SRVR-R), which forwards it to 192.168.28.2 (P).
2. The packet arrives on P's F0/0 as plain IP. P's policy route matches ACL g1 (source 10.1.1.0/24), so it applies `set vrf ca`.
3. P looks up 4.4.4.4 in the VRF ca routing table, finds BGP next hop 1.1.1.1 (PE1), and adds the VPN label.
4. PE1 removes the label and delivers the packet to CE-A-1.

![Traceroute with label](images/17-server1-traceroute-ca1.png)

---

## 5. Problem and fix

**Symptom:** customers could not ping their servers.

**Diagnosis:** the routes looked right on the PEs, so I checked the policy route on P with `show route-map`. It showed zero matches, which meant the ACL never matched anything. I then asked which packets actually arrive on F0/0: the server replies, not the customer requests.

**Root cause:** two things were wrong.
1. **The ACL described the wrong direction.** The old `g1` matched source 4.4.4.4 and destination 10.1.1.1 (the request), but the policy is applied inbound on F0/0, where only the reply arrives (source 10.1.1.1, destination 4.4.4.4). Nothing could match.
2. **The action was wrong.** `set ip next-hop 192.168.28.8` would send the reply straight back to SRVR-R, the router it came from. The packet needed a lookup in a different routing table, so the action had to be `set vrf`.

Also, `match ip address g1 g2` in a single sequence cannot send Customer A and Customer B traffic to different VRFs, so two sequences (10 and 20) were needed.

**Original (broken) config:**
```
ip access-list extended g1
 permit ip host 4.4.4.4 host 10.1.1.1
 permit ip host 5.5.5.5 host 10.1.1.1
!
route-map ca-cb-srvrs permit 10
 match ip address g1 g2
 set ip next-hop 192.168.28.8
```

**Fixed config:**
```
ip access-list extended g1
 permit ip 10.1.1.0 0.0.0.255 any
ip access-list extended g2
 permit ip 20.1.1.0 0.0.0.255 any
!
route-map ca-cb-srvrs permit 10
 match ip address g1
 set vrf ca
route-map ca-cb-srvrs permit 20
 match ip address g2
 set vrf cb
!
interface FastEthernet0/0
 ip policy route-map ca-cb-srvrs
```

**Proof it works:** `show route-map` counters on P after the pings:

![Route-map counters](images/15-ca-cb-srvrs-routemap.png)

Sequence 10 matched 43 packets, sequence 20 matched 30. Sequence 20 counted 3420 bytes, and 3420 / 30 = 114 bytes per packet: 100 bytes of ICMP echo reply (the default ping size) plus 14 bytes of Ethernet header, so those are ping replies. Sequence 10 averaged about 111 bytes (4770 / 43) because it also counted smaller traceroute replies.

**Lesson:** write a policy-routing ACL from the point of view of the packet as it arrives on the interface where the policy is applied, not from the point of view of the conversation.

Note: `g1` means "group 1" (Customer A's server subnet) and `g2` means "group 2" (Customer B's).

---

## 6. Verification

### Control plane

| Check | Command | Evidence |
|-------|---------|----------|
| OSPF neighbors up | `show ip ospf neighbor` (P) | ![](images/02-ospf-neighbors.png) |
| LDP neighbors up | `show mpls ldp neighbor` (P) | ![](images/03-ldp-neighbors.png) |
| BGP VPNv4 sessions up | `show bgp vpnv4 unicast all summary` (P) | ![](images/04-bgp-vpnv4-summary.png) |
| VRFs and interfaces | `show ip vrf` (PE1) | ![](images/05-pe1-vrf.png) |
| Customer routes on P, CA | `show ip route vrf ca` | ![](images/06-p-vrf-ca-routes.png) |
| Customer routes on P, CB | `show ip route vrf cb` | ![](images/07-p-vrf-cb-routes.png) |
| Label forwarding on P | `show mpls forwarding-table` | ![](images/10-p-mpls-forwarding.png) |

**Why P shows 4 prefixes received from each PE:** each PE advertises 4 VPNv4 prefixes. PE1 sends 192.168.14.0/24 and 4.4.4.4/32 (VRF ca) plus 192.168.16.0/24 and 6.6.6.6/32 (VRF cb). PE2 sends 192.168.35.0/24 and 5.5.5.5/32 (ca) plus 192.168.37.0/24 and 7.7.7.7/32 (cb).

### Connectivity (all from the CE loopback as source)

| Test | Expected | Evidence |
|------|----------|----------|
| CE-A-1 and CE-A-2 to 10.1.1.1 | Success | ![](images/11-ping-ca-to-srvr1.png) |
| CE-B-1 and CE-B-2 to 20.1.1.1 | Success | ![](images/12-ping-cb-to-srvr2.png) |
| Site to site (A1-A2, B1-B2) | Success | ![](images/13-ping-site-to-site.png) |

### Isolation

| Test | Expected | Evidence |
|------|----------|----------|
| CE-A to 20.1.1.1 | Fail | ![](images/14-isolation-tests.png) |
| CE-B to 10.1.1.1 | Fail | (same screenshot) |
| PE1 CA table has no CB routes | Confirmed: no 20.1.1.0/24, 6.6.6.6 or 7.7.7.7 | ![](images/08-pe1-vrf-ca-routes.png) |
| PE1 CB table has no CA routes | Confirmed: no CA routes present | ![](images/09-pe1-vrf-cb-routes.png) |

**Why CA fails with `.....` but CB fails with `UUUUU`:** CE-A-1 has no route to 20.1.1.0/24, because the `map45` filter never gave it one, so the ping dies on the CE itself and times out. CE-B-1 has a default route, so the packet reaches PE1, which looks in VRF cb, finds no 10.1.1.0/24, and sends back "destination unreachable" (`U`). Both prove isolation, through different mechanisms (route filtering vs. an empty VRF lookup).

---

## 7. Known limitations

- P doubles as a PE for the server link (it has VRFs and policy routing). This is a lab shortcut, not typical provider design.
- SRVR-R is shared by both customers, so its own ICMP replies (traceroute hop 3, source 192.168.28.8) match neither ACL and are dropped on P. Traceroute shows `* * *` there; end-to-end traffic is unaffected.
- No redundancy: a single P and a single path between the PEs.
- No route reflector: iBGP is a full mesh of only 3 routers, which doesn't scale (n(n-1)/2 sessions).
- No security hardening: no passwords, privilege 15 on the console, vty left open.
- Mixed IOS versions (c7200 and c3725) on emulated devices, so behavior and performance differ from real hardware.

**What I would do differently in a real network:** keep P as a pure label-switching router and attach the servers to a PE inside a shared-services VRF, using route-target import/export (an extranet) instead of static routes and policy routing. I would also use a route reflector, eBGP as the PE-CE protocol, a redundant core, and proper hardening (AAA, vty ACLs, control-plane protection).

---

## 8. Reproduce it

1. GNS3 with IOS images c7200 for PEs and c3725 for the rest.
2. Build the topology in `images/01-topology.png` (interface names are in the configs).
3. Paste each file from [`configs/`](configs/) into the matching router.
4. Run the tests in section 6 from the CE loopbacks.

---

## 9. What I learned

- RD and RT solve different problems: the RD makes prefixes unique, the RT decides which VRFs import them. A route-target typo breaks routing while the BGP session stays up.
- An MPLS VPN packet can carry two labels: an outer transport label from LDP and an inner VPN label from BGP. PHP removes the outer one before the last hop.
- Policy-routing ACLs must be written from the point of view of the packet arriving on the interface, and `show route-map` counters are the fastest way to see whether they match.

---

## Repository layout

```
.
├── isp-routing/    # GNS3 lab file
├── README.md
├── configs/        # final running-config of every device
└── images/         # numbered evidence, referenced above
```
