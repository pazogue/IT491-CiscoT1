# Multi-Site Enterprise Network Infrastructure

**NJIT IT491 | Cisco CCNA-05 | Fall 2026**

A team capstone simulating secure enterprise connectivity between a headquarters and two branch offices using Cisco Packet Tracer. This personal fork preserves the team's original configuration checkpoints and highlights my contributions for portfolio review.

## Architecture

```mermaid
flowchart LR
  HQ[HQ: Users / Servers / Voice VLANs] --- R[HQ edge router]
  R --- WAN[Simulated ISP infrastructure]
  WAN --- B1[Branch 1]
  WAN --- B2[Branch 2]
  R -. IPsec VPN .- B1
  R -. IPsec VPN .- B2
```

Conceptual diagram, not a physical deployment or exact port map.

## Team implementation

- VLAN segmentation and inter-VLAN routing
- Site-to-site IPsec VPNs between HQ and branches
- NAT/PAT with VPN traffic exemption
- WAN redundancy using primary and backup routes
- QoS classification, marking and WAN queuing
- Access control lists and edge filtering

## My contributions — Pablo Azogue

- IPsec verification and evidence collection
- Branch connectivity and application-access testing
- Troubleshooting and documenting observed network behavior
- Presenting implementation and verification results as part of the team

## Verification highlights

The team's capstone presentation reported 13 of 15 tests passed. In my Branch 1 verification, access to HQ servers was demonstrated with ICMP and HTTP/HTTPS tests. IPsec encapsulation counters increased from 103 to 137 and decapsulation counters from 21 to 43 during testing, supporting evidence of encrypted tunnel traffic. These are reported capstone observations, not a fresh execution of the simulation.

## Explore the project

- [Week 8 final freeze fix](wk8-freeze-final-fix.pkt) — latest-named final candidate; exact submitted version not independently confirmed.
- [Week 8 final freeze](wk8-freeze-final.pkt)
- [IPsec configuration checkpoint](wk4-IPsec-Config-Checkpoint.pkt)
- [WAN failover checkpoint](wk7-failover-checkpoint.pkt)

Open a downloaded `.pkt` file using a compatible version of Cisco Packet Tracer. Review the topology and use relevant IOS show commands to inspect routing, VLANs, IPsec security associations and QoS. The files are educational simulations, not production-ready configurations.

## Skills demonstrated

Cisco IOS, routing and switching, network segmentation, secure connectivity, infrastructure reliability, troubleshooting, verification and technical documentation. These skills transfer to enterprise infrastructure and regulated manufacturing IT; this project does not claim pharmaceutical or GxP validation experience.

## Attribution

Team project originally hosted at [kh465/IT491-CiscoT1](https://github.com/kh465/IT491-CiscoT1). This fork documents my individual contributions while crediting the team's shared implementation. Existing project files are preserved. No upstream changes are intended.
