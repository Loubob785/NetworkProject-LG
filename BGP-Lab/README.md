# BGP Lab — eBGP Across Three Autonomous Systems with OSPF

**Built:** December 10, 2026 · Cisco Packet Tracer (1941 routers)
**Part of:** LabCore — hands-on labs documenting the skills behind my CCNA

## Goal

Configure BGP peering between autonomous systems with OSPF as the internal
routing protocol, verify neighbor adjacencies and route advertisement, and
prove end-to-end connectivity between LANs in different ASes.

## Topology

```
                    eBGP
   AS 65001  ─────────────────  AS 65002
  ┌────────┐  203.0.113.0/30  ┌────────┐
  │   R1   │─────────────────│   R3   │
  │ 1.1.1.1│                 │ 3.3.3.3│
  └───┬────┘                 └───┬────┘
      │ eBGP + OSPF              │ 10.2.0.1/24
      │ 192.168.12.0/30          │ (LAN, PC-B 10.2.0.10)
  ┌───┴────┐
  │   R2   │  AS 65003
  │ 2.2.2.2│
  └───┬────┘
      │ 10.1.0.1/24
      │ (LAN, PC-A 10.1.0.10)
```

- **R1** — AS 65001, edge router. eBGP to both R3 and R2.
- **R2** — AS 65003, inside router. Learns the far LAN (10.2.0.0/24) through BGP.
- **R3** — AS 65002, the "other network" (ISP/partner side).

## Addressing

| Device | Interface | Address | Notes |
|---|---|---|---|
| R1 | Loopback0 | 1.1.1.1/32 | BGP router-id |
| R1 | Gig0/0 → R2 | 192.168.12.1/30 | OSPF + eBGP link |
| R1 | Gig0/1 → R3 | 203.0.113.1/30 | eBGP link |
| R2 | Loopback0 | 2.2.2.2/32 | BGP router-id |
| R2 | Gig0/0 → R1 | 192.168.12.2/30 | OSPF + eBGP link |
| R2 | Gig0/1 (LAN) | 10.1.0.1/24 | PC-A 10.1.0.10, gateway 10.1.0.1 |
| R3 | Loopback0 | 3.3.3.3/32 | BGP router-id |
| R3 | Gig0/0 → R1 | 203.0.113.2/30 | eBGP link |
| R3 | Gig0/1 (LAN) | 10.2.0.1/24 | PC-B 10.2.0.10, gateway 10.2.0.1 |

## Design note — why three ASes

The original design had R1 and R2 sharing AS 65001 with iBGP between them.
Packet Tracer does not support iBGP in any version ("Cisco Packet Tracer does
not support internal BGP in this version. Only external neighbors are
supported."), so R2 was moved to its own AS 65003 and peers with R1 over eBGP.
The skills proven are the same: neighbor adjacencies, route advertisement,
and routes transiting R1 between two AS borders.

On real IOS, R1–R2 would be iBGP over loopbacks with `next-hop-self` on R1 —
without it, R2 would learn 10.2.0.0/24 with an unreachable next hop
(203.0.113.2) and the route would be unusable.

## What was verified

- OSPF adjacency R1↔R2 FULL (`show ip ospf neighbor`)
- eBGP neighbors Established on both borders (`show ip bgp summary`)
- R1 BGP table: 10.1.0.0/24 via 192.168.12.2, 10.2.0.0/24 via 203.0.113.2
  (`show ip route bgp`)
- R2 learned 10.2.0.0/24 and 3.3.3.3/32 through BGP via R1
- R3 learned 10.1.0.0/24 through BGP via R1
- End-to-end ping PC-A (10.1.0.10) → PC-B (10.2.0.10) successful

See `verification.txt` for captured output. Router configurations are in
`R1-config.txt`, `R2-config.txt`, and `R3-config.txt`.

## What I learned

- **eBGP vs iBGP:** eBGP peers between different ASes (AD 20); iBGP peers
  inside one AS (AD 200) and doesn't rewrite the next hop, which is why
  `next-hop-self` exists. Packet Tracer's lack of iBGP support forced a
  design change mid-build — adapting the topology instead of abandoning the
  lab was the right call.
- **BGP `network` statements only advertise routes already in the routing
  table.** The LAN networks didn't appear in BGP until PCs were cabled to
  R2/R3 Gig0/1 — with nothing connected, the interfaces were down and the
  routes didn't exist to advertise.
- **OSPF + BGP together:** OSPF carries internal reachability (loopbacks,
  inside LAN); BGP carries routes between organizations. Employers expect
  the pair together, and this lab runs both.
- **The fault that wasn't BGP:** end-to-end ping failed with 100% loss while
  every routing table was correct. The cause was PC-A's default gateway
  typed as 10.0.10.1 instead of 10.1.0.1. Same-subnet gateway ping still
  passed, which made it look like a routing problem. Checking the tables
  first cleared BGP; checking the endpoint found the typo. Verify layer by
  layer before blaming the protocol.
- **Simulator limits are real:** Packet Tracer's `ping` has no `source`
  option, so router-sourced pings can fail on the return path even with
  correct routing. The PC-to-PC ping is the honest end-to-end test.
