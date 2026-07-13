# NetPractice

![Type](https://img.shields.io/badge/type-Networking-teal) ![Format](https://img.shields.io/badge/format-JSON_configs-lightgrey)

TCP/IP addressing exercises: each level presents a broken network diagram to fix by filling in the missing IP addresses, subnet masks and routes until every packet reaches its destination. This repo contains the exported solutions for all 10 levels (`level1.json` → `level10.json`).

## What a level looks like

```mermaid
flowchart LR
    subgraph LAN_A["LAN A — 104.198.14.0/27"]
        H1["host A1<br/>104.198.14.1/27"]
        H2["host A2<br/>104.198.14.2/27"]
    end
    subgraph LAN_B["LAN B — 104.198.14.32/27"]
        H3["host B1<br/>104.198.14.33/27"]
    end
    R["router R<br/>if0: 104.198.14.30/27<br/>if1: 104.198.14.62/27"]
    I((Internet<br/>default route → R))
    H1 --- R
    H2 --- R
    R --- H3
    R --- I
```

Constraints to satisfy:

- hosts on the same LAN share a network (`IP & mask` identical)
- no address collisions; network and broadcast addresses stay unused
- private ranges never leak to the Internet side
- every routing table has a reachable next hop

## Difficulty progression

| Levels | Content |
|:---:|---|
| 1–3 | same-subnet reasoning, valid host ranges, /24 masks |
| 4–6 | routers with multiple interfaces, default routes `0.0.0.0/0` |
| 7–8 | subnetting a range into non-overlapping /25 → /30 slices |
| 9–10 | multi-router topologies, route chains, Internet gateway rules |

## Method

1. Convert the mask to its prefix (`255.255.255.128` = `/25`) and compute the block size (`2^(32−prefix)`).
2. Write down each subnet's network and broadcast — usable hosts live strictly between them.
3. Match both ends of every link: same subnet, different host bits.
4. Follow each packet hop by hop through the routing tables.
