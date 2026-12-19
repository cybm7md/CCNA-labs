# CCNA Labs Workspace

This folder holds the working copy of all Packet Tracer labs for the article `article.md`.
Original files in `../my file ccna` are **not modified**. Every file here is a copy.
New `.pka` files (built in Packet Tracer) and screenshots go into the folders below.

## Folder Structure

```
labs/
├── README.md                              (this file)
├── PKA_CHECKLIST.md                       (43 screenshots → .pka, Initial/Answer states, assessment items)
├── 01-subnetting-vlsm/                    (6 .pkt)
├── 02-switching-vlans/                    (7 .pkt)
├── 03-stp-etherchannel/                   (3 .pkt, includes 12-etherchannel-summary.pkt)
├── 04-ipv4-routing-nat-gre/               (14 .pkt)
│   └── 23-hsrp/                           NEW — 23-hsrp-standby.pkt + TOPOLOGY.md, R1.txt, R2.txt, SW1.txt
├── 05-ipv6/                               (7 .pkt)
├── 06-security/                           (4 .pkt)
├── 07-management-dhcp/                    (6 .pkt)
│   ├── 36-ntp/                            NEW — 36-ntp.pkt + TOPOLOGY.md, R1.txt (key 10, password Cisco123)
│   └── 39-cdp-lldp/                       NEW — 39-cdp-lldp.pkt + TOPOLOGY.md, R1.txt, R2.txt, SW1.txt
├── 09-wireless/                           (2 .pkt)
└── bonus/                                 (3 .pkt, includes final-project.pkt)
```

Totals: **48 copied `.pkt` files** (all 48 files from `../my file ccna`, unmodified) plus **4 new `.pkt` files** (`03-stp-etherchannel/12-etherchannel-summary.pkt`, `04-ipv4-routing-nat-gre/23-hsrp/23-hsrp-standby.pkt`, `07-management-dhcp/36-ntp/36-ntp.pkt`, `07-management-dhcp/39-cdp-lldp/39-cdp-lldp.pkt`) = **52 `.pkt` files**, plus 3 new lab folders with copy-paste Cisco IOS configs and topology tables.
`مشروع الهدف.pkt` is copied as `final-project.pkt` (same name used in `article.md` links).

## Top 10 Priority Labs (build and capture these first)

These 10 screenshots are the core proof for Parts 1–6 and cover the most-used commands.
Work top to bottom. Detailed steps for each one are in `PKA_CHECKLIST.md`.

| Priority | Screenshot # | Target screenshot (`the CCNA Doc/images/`) | Source file (in `labs/`) | Target `.pka` |
|---:|---:|---|---|---|
| 1 | 4 | `04-vlan-topology.png` | `02-switching-vlans/VLANs.pkt` | `04-vlan-topology.pka` |
| 2 | 5 | `05-show-vlan-brief.png` | `02-switching-vlans/VLANs.pkt` | `05-show-vlan-brief.pka` |
| 3 | 8 | `08-router-on-stick.png` | `02-switching-vlans/Inter-Vlan Routing.pkt` | `08-router-on-stick.pka` |
| 4 | 10 | `10-stp-root.png` | `03-stp-etherchannel/Spanning Tree Protocol.pkt` | `10-stp-root.pka` |
| 5 | 12 | `12-etherchannel-summary.png` | `03-stp-etherchannel/12-etherchannel-summary.pkt` | `12-etherchannel-summary.pka` |
| 6 | 16 | `16-ospf-topology.png` | `04-ipv4-routing-nat-gre/OSPF.pkt` | `16-ospf-topology.pka` |
| 7 | 17 | `17-ospf-neighbors.png` | `04-ipv4-routing-nat-gre/OSPF.pkt` | `17-ospf-neighbors.pka` |
| 8 | 21 | `21-nat-translations.png` | `04-ipv4-routing-nat-gre/NAT (Network Address Tranlation).pkt` | `21-nat-translations.pka` |
| 9 | 30 | `30-acl-verification.png` | `06-security/Port Security ACL.pkt` | `30-acl-verification.pka` |
| 10 | 43 | `43-wlc-topology.png` | `09-wireless/Wi-Fi LAN Controler.pkt` | `43-wlc-topology.pka` |

## What Each Folder Holds

| Folder | Article part | `.pkt` files |
|---|---|---:|
| `01-subnetting-vlsm` | Part 1 | 6 |
| `02-switching-vlans` | Part 2 (VLANs, trunks, VTP, Router-on-a-Stick, SVI) | 7 |
| `03-stp-etherchannel` | Part 3 | 3 |
| `04-ipv4-routing-nat-gre` | Part 4 (static, RIPv2, OSPF, NAT, GRE) + `23-hsrp/` | 13 + new |
| `05-ipv6` | Part 5 | 7 |
| `06-security` | Part 6 (ACL, DHCP snooping, port security, STP guards, SSH) | 4 |
| `07-management-dhcp` | Part 7 (Syslog, SNMP, TFTP, traceroute) + `36-ntp/`, `39-cdp-lldp/` | 4 + new |
| `09-wireless` | Part 9 (wireless DHCP, WLC) | 2 |
| `bonus` | Bonus labs (homework, challenges, final project) | 3 |
| **Total** | | **48** |

## New Labs (built in Packet Tracer)

These labs were built from scratch for this guide. Each folder holds a ready `.pkt` file, a `TOPOLOGY.md` with the wiring and addressing table, and copy-paste Cisco IOS configs (`.txt`). `.pka` activity files are not included; build them in the Activity Wizard if you want self-scoring practice.

| Lab | Folder | Files | Article section |
|---|---|---|---|
| 23 HSRP | `04-ipv4-routing-nat-gre/23-hsrp/` | `23-hsrp-standby.pkt`, `TOPOLOGY.md`, `R1.txt`, `R2.txt`, `SW1.txt` | 4.6 |
| 36 NTP | `07-management-dhcp/36-ntp/` | `36-ntp.pkt`, `TOPOLOGY.md`, `R1.txt` (`key 10`, password `Cisco123`; SRV1 GUI steps inside) | 7.2 |
| 39 CDP/LLDP | `07-management-dhcp/39-cdp-lldp/` | `39-cdp-lldp.pkt`, `TOPOLOGY.md`, `SW1.txt`, `R1.txt`, `R2.txt` | 7.5 |

Addressing rules used: RFC 1918 (`192.168.1.0/24`) for LAN labs and RFC 5737 (`203.0.113.x`) in article examples. Device names are neutral (`R1`, `R2`, `SW1`, `PC1`, `SRV1`). No personal names, cities or passwords from the source notes are copied.

## How to Build a `.pka` and Capture the Screenshot

1. Open the source `.pkt` in Cisco Packet Tracer. Put the devices in the **Initial Network** state (topology and cabling only, solution commands removed). Save this copy.
2. Open **Activity Wizard** → **Assessment** → **Check Activity** and take snapshot 1 (Initial Network).
3. Add the listed **Assessment Items** (interfaces, routing table, configuration text, show command output, connectivity test).
4. Apply the solution from `article.md` (the **Answer Network** state). Take snapshot 2.
5. Run **Verify**. Expected result: **0%** in the Initial Network and **100%** in the Answer Network. Fix items until both scores match.
6. Save as the target `.pka` in the same folder as the source `.pkt`.
7. Go to the Answer Network, open the exact device window/CLI, crop out the taskbar and personal names, and save the screenshot with the exact filename into `E:\System files\Documents\CCNA\the CCNA Doc\images\`.

## Notes and Issues Found

- **IPv6 static link case:** `article.md` links to `IPv6 Static by exit interface.pkt`, but the real file name is `IPV6 Static by exit interface.pkt` (capital `IPV6`). GitHub links are case-sensitive. Do not change it now; fix before publishing (see final summary).
- **Duplicate file:** `IPV6 Basic with out any edit - Copy.pkt` is a duplicate of `IPV6 Basic with out any edit.pkt`. Both are copied; use the original for lab 25.
- **`VLAN challenge 3 Not Done.pkt`** is used for lab 12 (EtherChannel) but must be checked in Packet Tracer first — it may contain no EtherChannel config yet.
- **`Link Routers.pkt` / `MAN Network.pkt`:** check which one holds the static route exercise before building lab 13/14.
- **ACL site:** check whether ACLs live in `Port Security ACL.pkt` or `Layer 2 of Security.pkt` before lab 30.
- **DHCP relay site:** check `Inter-Vlan Routing and vlsm.pkt` for the `ip helper-address` exercise (lab 41).
- **Wi-Fi DHCP.pkt:** check for the DHCP pool/binding to use in lab 42.
- **Source assets not copied:** the `.md`, `.xlsx`, `.png` and `.jpg` files in `my file ccna` (course notes and homework pictures) were not copied. Only `.pkt` files were copied, as requested.
- **Publishing state:** labs and images are uploaded to `cybm7md/CCNA-labs`. The dev.to post stays an unpublished draft (`published: false`). `article.md` contains the real Telegram link `https://t.me/ccna_m7md`.
