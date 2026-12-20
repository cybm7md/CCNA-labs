# CCNA 200-301 Packet Tracer Labs and Screenshots

Practice labs and verified Packet Tracer screenshots for the article **CCNA 200-301 Packet Tracer Labs: The Complete Practical Guide (Subnetting to Security)**.

Open every `.pkt` and `.pka` file with Cisco Packet Tracer.

## Structure

```text
.
├── practical-labs/  28 auto-graded .pka activities (scored, with Activity Wizard assessment)
├── labs/            52 Packet Tracer .pkt files in topic folders + new lab configs (R1.txt, SW1.txt, TOPOLOGY.md)
└── images/          cover-ccna-labs.png + 43 verified lab screenshots (01-*.png to 43-*.png)
```

### Auto-graded labs (`practical-labs/`)

Each `.pka` file opens with an assessment. The initial network scores 0%. Configure the solution and click **Check Results** to reach 100%.

| # | Lab (`.pka` download) | Topic | Article section |
|---:|---|---|---|
| 01 | [01-subnetting.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/01-subnetting.pka) | IPv4 addressing, masks and prefixes | 1.1 |
| 02 | [02-summarization.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/02-summarization.pka) | Route summarization | 1.4 |
| 03 | [03-vlans.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/03-vlans.pka) | VLANs and access ports | 2.1 |
| 04 | [04-trunking.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/04-trunking.pka) | Trunks, 802.1Q and DTP | 2.2 |
| 05 | [05-vtp.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/05-vtp.pka) | VTP | 2.3 |
| 06 | [06-router-on-stick.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/06-router-on-stick.pka) | Inter-VLAN routing (Router-on-a-Stick) | 2.4 |
| 07 | [07-svi-management.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/07-svi-management.pka) | SVI and remote management | 2.5 |
| 08 | [08-stp-root.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/08-stp-root.pka) | STP root bridge | 3.1 |
| 09 | [09-etherchannel-lacp.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/09-etherchannel-lacp.pka) | EtherChannel with LACP | 3.3 |
| 10 | [10-static-routing.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/10-static-routing.pka) | Static and default routes | 4.2 |
| 11 | [11-ripv2.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/11-ripv2.pka) | RIPv2 | 4.3 |
| 12 | [12-ospf-single-area.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/12-ospf-single-area.pka) | OSPFv2 single area | 4.4 |
| 13 | [13-ospf-multiarea.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/13-ospf-multiarea.pka) | OSPFv2 multi-area | 4.4 |
| 14 | [14-nat-pat.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/14-nat-pat.pka) | NAT and PAT | 4.5 |
| 15 | [15-hsrp.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/15-hsrp.pka) | HSRP | 4.6 |
| 16 | [16-gre-tunnel.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/16-gre-tunnel.pka) | GRE site-to-site tunnel | 4.7 |
| 17 | [17-ipv6-static.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/17-ipv6-static.pka) | IPv6 static routes | 5.2 |
| 18 | [18-ipv6-ripng.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/18-ipv6-ripng.pka) | RIPng | 5.3 |
| 19 | [19-ipv6-ospfv3.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/19-ipv6-ospfv3.pka) | OSPFv3 | 5.4 |
| 20 | [20-ipv6-tunnel.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/20-ipv6-tunnel.pka) | IPv6 over IPv4 tunnel | 5.5 |
| 21 | [21-dhcp-snooping.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/21-dhcp-snooping.pka) | DHCP snooping | 6.2 |
| 22 | [22-port-security-acl.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/22-port-security-acl.pka) | ACLs and port security | 6.3 |
| 23 | [23-stp-guards.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/23-stp-guards.pka) | Root Guard and BPDU Guard | 6.4 |
| 24 | [24-sshv2.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/24-sshv2.pka) | SSHv2 hardening and login banner | 6.5 |
| 25 | [25-ntp.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/25-ntp.pka) | NTP | 7.2 |
| 26 | [26-cdp-lldp.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/26-cdp-lldp.pka) | CDP and LLDP | 7.5 |
| 27 | [27-dhcp-relay.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/27-dhcp-relay.pka) | DHCP server, relay and client | 7.7 |
| 28 | [28-wlc-wireless.pka](https://github.com/cybm7md/CCNA-labs/raw/main/practical-labs/28-wlc-wireless.pka) | WLC and lightweight APs | 9.6 |

**Lab-specific notes:**

- `24-sshv2.pka`: the initial `enable` password is `Cisco123!`.
- `28-wlc-wireless.pka`: the assessment grades the association of a wireless client to the SSID `IT`.

### Practice labs (`labs/`)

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
