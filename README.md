# Networking — CCNA Practice Labs

Cisco Packet Tracer topologies I built while preparing for and after completing the **CCNA
(Cisco Certified Network Associate, certified January 2026)**.

These are my own practice builds, not course-supplied exercise files. Each one started from an
empty canvas: I chose the topology, addressed it, configured it, broke it, and verified it. The
later files deliberately stack several topics into one topology, because configuring OSPF on a
network that also has ROAS trunking and DHCP snooping is a different problem from configuring
each in isolation.

**Prathamesh Ranjane** · Pune, India · [pratham.s.ranjane@gmail.com](mailto:pratham.s.ranjane@gmail.com)
· [LinkedIn](https://www.linkedin.com/in/prathamesh-ranjane)

---

## Opening these files

Each `.pkt` requires **Cisco Packet Tracer 8.x** (free with a Cisco Networking Academy account).
Download: https://www.netacad.com/courses/packet-tracer

Files are binary and encrypted by Packet Tracer, so GitHub cannot render or diff them — download
and open locally. Running configs live inside each file; use `show running-config` on any device.

---

## The labs

Ordered roughly as I built them, which is also easiest-to-hardest.

| Lab | Topic area |
|---|---|
| `Routing Fundamentals.pkt` | Static routing, directly connected and remote networks, next-hop vs exit-interface, route verification |
| `VLAN,NATIVE,TRUNK.pkt` | VLAN creation and access-port assignment, 802.1Q trunking, native-VLAN configuration and mismatch behaviour |
| `ROAS VLAN.pkt` | Router-on-a-Stick — inter-VLAN routing over a single trunk using subinterfaces with 802.1Q encapsulation |
| `OSPF Lab.pkt` | OSPFv2 single-area: process and router IDs, network statements with wildcard masks, neighbour adjacency, cost and DR/BDR behaviour |
| `Layer2 Comprehensive Practice.pkt` | Combined Layer 2 build — VLANs, trunking and switching behaviour exercised together rather than separately |
| `ACL.pkt` | Standard and extended access control lists: numbered and named, placement direction, wildcard masks, implicit deny |
| `Dynamic NAT.pkt` | Dynamic NAT with an address pool — inside/outside interface designation, pool exhaustion behaviour, translation table verification |
| `PAT.pkt` | Port Address Translation (NAT overload) — many-to-one translation on a single public address, port tracking |
| `DHCP config.pkt` | DHCP server configuration, address pools, excluded addresses, default gateway and DNS options, DHCP relay |
| `L2 Security.pkt` | Layer 2 hardening — port security, MAC address limiting, violation modes, unused-port shutdown |
| `DHCP_snooping_DAI_VLAN_ROAS.pkt` | DHCP snooping with trusted/untrusted ports plus Dynamic ARP Inspection, layered onto a VLAN + Router-on-a-Stick topology |
| `DHCP_snooping_DAI_VLAN_ROAS_OSPF.pkt` | The above with OSPF routing added — the most complete build here, combining L2 security, inter-VLAN routing and dynamic routing in one topology |

---

## What this covers against the CCNA 200-301 blueprint

- **Network fundamentals** — IPv4 addressing, subnetting, interface configuration, cabling
- **Network access** — VLANs, access and trunk ports, 802.1Q, native VLAN, Layer 2 switching
- **IP connectivity** — static routes, OSPFv2 single-area, route selection and verification
- **IP services** — DHCP server and relay, NAT (static pool, dynamic, PAT)
- **Security fundamentals** — ACLs (standard and extended), port security, DHCP snooping,
  Dynamic ARP Inspection, device-access hardening

Troubleshooting ran throughout: `show ip route`, `show ip ospf neighbor`, `show vlan brief`,
`show interfaces trunk`, `show ip nat translations`, `show port-security`, `show ip dhcp snooping`,
plus `ping` and `traceroute` to confirm behaviour rather than assume it.

---

## Related work

Networking knowledge applied outside Packet Tracer:

- **Security Log Analysis & Alert Generation Tool** — Python tool that parses security logs from
  network devices, identifies events such as failed login attempts and denied connections,
  categorises them by severity, and extracts timestamps, source IPs and event types into summary
  reports.
- **[grepMo](https://grepmo.com)** — live platform that converts raw vulnerability-scanner output
  (Nmap, Nessus, Burp Suite, OWASP ZAP) into structured security assessment reports with CVSS 3.1
  scoring and CVE enrichment from the NVD. Built and deployed end to end.

## Certifications

- **CCNA 200-301** — certified January 2026
- **CompTIA Security+** — in progress

---

## A note on scope

This repository contains **only labs I built myself**. Course-supplied exercise files from
third-party CCNA training material are deliberately excluded — they are not my work and
redistributing them would not be mine to do.
