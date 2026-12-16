# Validation evidence and limitations

Source: CCNA-05 Master Project Evidence, pp. 3–4, 7–11, 14–19; Showcase Flyer, p. 1.

| Evidence | Recorded observation |
|---|---|
| Baseline BR1 and BR2 connectivity | Successful ping replies after baseline setup |
| Feature spike IKE | QM_IDLE / ACTIVE shown at BR1 and HQ |
| Feature spike IPsec counters | Initial screenshot shows zero counters; negotiation alone is not proof of encrypted payload traffic |
| Week 4 BR1 IPsec | Nonzero encryption and decryption counters for HQ server subnet |
| Branch PAT | Successful simulated internet pings and translation entries |
| Static publishing | External TCP/80 connection opens; nonpublished TCP/443 and direct internal pings fail |
| QoS | Policy and interface output captured; early priority class counters zero |

The team defined 15 acceptance tests. This summary is selective, not an independent rerun or complete pass/fail audit.

## Limitations

Packet Tracer does not expose real ciphertext or realistic voice latency/jitter/load measurements. DSCP copying into the outer ESP header was not confirmed. Ordinary internet PAT is bound to primary branch WAN interfaces, so backup internet access is a known limitation. No production hardware or full telephony deployment.

No plaintext keys or passwords are reproduced in this document.
