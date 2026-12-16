# Technical overview

Source: CCNA-05 Master Project Evidence, pp. 1, 12–14; CCNA-05 Showcase Flyer, p. 1 (Fall 2026).

The simulated inventory includes six ISR 4331 routers, one Catalyst 3560 multilayer switch, three Catalyst 2960 access switches, eight PCs, four IP phones and two HQ servers.

| Capability | Design |
|---|---|
| Segmentation | HQ users, servers and voice VLANs; multilayer switching |
| VPN | Site-to-site IPsec between HQ and each branch |
| NAT | PAT for internet access; exemption for protected traffic; one published HQ web service |
| QoS | LAN ingress marking; WAN egress queuing; voice priority 30%, business class 40% |
| Resilience | Primary and backup branch WAN paths |
| Filtering | Edge ACLs and selective service exposure |

The final evidence identifies wk8-freeze-final-fix.pkt as the final build. Lab credentials are intentionally omitted. The HQ has a single provider-facing link in the supplied topology; branch redundancy does not imply complete HQ redundancy.

This project demonstrates infrastructure testing and documentation skills transferable to regulated IT, but does not constitute GxP validation or production experience.
