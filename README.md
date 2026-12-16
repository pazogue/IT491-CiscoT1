# Secure Branch WAN Edge Services

**NJIT IT491 · Team CCNA-05 · Fall 2026**

A simulated enterprise WAN connecting headquarters and two branch offices with secure connectivity, traffic management and redundant branch WAN paths.

## Network architecture

```mermaid
flowchart LR
  BR2[Branch 2] --- A[ISP-A]
  BR2 --- B[ISP-B]
  BR1[Branch 1] --- A
  BR1 --- B
  A --- I[Simulated Internet]
  B --- I
  A --- HQ[HQ edge router]
  HQ --- DS[HQ distribution switch]
  DS --- SW[HQ access switch]
  SW --- LAN[Users / Servers / Voice]
```

Conceptual view. Actual Packet Tracer topology screenshot is pending upload.

## My role — Pablo Azogue | Network Security & VPN

- Contributed to site-to-site IPsec configuration, crypto policies and traffic filtering.
- Verified branch-to-HQ connectivity and VPN security associations.
- Collected technical evidence, troubleshot network behavior and presented team results.

## Team implementation

VLAN segmentation, inter-VLAN routing, IPsec VPNs, NAT/PAT and VPN exemption, QoS marking and queuing, ACLs, static routing and branch WAN failover.

## Explore

- [Final build](packet-tracer/final/wk8-freeze-final-fix.pkt) — identified in the master evidence document.
- [Earlier final freeze](packet-tracer/final/wk8-freeze-final.pkt)
- [Development checkpoints](packet-tracer/checkpoints/)
- [Technical overview](documentation/project-overview.md)
- [Validation evidence and limitations](documentation/validation-results.md)

Download a .pkt file and open it in Cisco Packet Tracer. This is an educational simulation, not a production configuration. Existing lab files may contain demonstration credentials; never reuse them.

## Attribution

Team project originally hosted at [kh465/IT491-CiscoT1](https://github.com/kh465/IT491-CiscoT1). Team: Holden Riefenstahl (PM), Pablo Azogue, Keven Henriques and Anass Quaye. Sponsor: Richard Thompson. This personal fork preserves the team's work and highlights my individual contributions.
