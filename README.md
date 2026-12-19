# CCNA 200-301 Packet Tracer Labs and Screenshots

Practice labs and verified Packet Tracer screenshots for the article **CCNA 200-301 Packet Tracer Labs: The Complete Practical Guide (Subnetting to Security)**.

Open every `.pkt` file with Cisco Packet Tracer.

## Structure

```text
.
├── labs/      52 Packet Tracer .pkt files in topic folders + new lab configs (R1.txt, SW1.txt, TOPOLOGY.md)
└── images/    cover-ccna-labs.png + 43 verified lab screenshots (01-*.png to 43-*.png)
```

### Labs (`labs/`)

| Folder | Topic | .pkt files |
|---|---|---:|
| `01-subnetting-vlsm/` | Subnetting, VLSM, route summarization | 6 |
| `02-switching-vlans/` | VLANs, trunks, VTP, Router-on-a-Stick, SVI | 7 |
| `03-stp-etherchannel/` | STP, STP guards, EtherChannel | 3 |
| `04-ipv4-routing-nat-gre/` | Static routes, RIPv2, OSPF, NAT/PAT, GRE + `23-hsrp/` | 14 |
| `05-ipv6/` | IPv6 addressing, static, RIPng, OSPFv3, tunnels | 7 |
| `06-security/` | ACLs, DHCP snooping, port security, STP guards, SSH | 4 |
| `07-management-dhcp/` | Syslog, NTP, SNMP, TFTP, CDP/LLDP, traceroute + `36-ntp/`, `39-cdp-lldp/` | 6 |
| `09-wireless/` | Wireless DHCP, WLC and lightweight APs | 2 |
| `bonus/` | Homework challenges and final project | 3 |
| **Total** | | **52** |

- `labs/README.md` — folder map and new lab details.
- `labs/PKA_CHECKLIST.md` — map of 43 screenshots to source `.pkt` files, initial/answer states and assessment items.

### Screenshots (`images/`)

- `cover-ccna-labs.png` — article cover image.
- `01-subnetting-ipconfig.png` through `43-wlc-topology.png` — 43 verified screenshots from Packet Tracer labs.

## Notes

- The 48 original `.pkt` files keep their original names. `final-project.pkt` is the renamed Arabic-named final project.
- Four new `.pkt` files were built for this guide: `12-etherchannel-summary.pkt`, `23-hsrp-standby.pkt`, `36-ntp.pkt` and `39-cdp-lldp.pkt`.
- All examples use documentation addresses (RFC 5737) or private ranges (RFC 1918). Passwords in lab files are lab-only demo values.
