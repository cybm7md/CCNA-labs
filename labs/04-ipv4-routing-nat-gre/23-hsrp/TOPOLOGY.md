# 23 — HSRP (First-Hop Redundancy) — New Lab

No `.pkt` file exists for HSRP in the source collection. Build this topology in Packet Tracer from a blank file, then apply the copy-paste configs `R1.txt`, `R2.txt` and `SW1.txt`.
Addresses match `article.md` section 4.6.

## Devices

| Device | Packet Tracer model | Role |
|---|---|---|
| R1 | 1941 | Intended HSRP **Active** router (priority 110 + preempt) |
| R2 | 1941 | Intended HSRP **Standby** router (priority 90) |
| SW1 | 2960-24TT | Layer 2 access switch (shared LAN) |
| PC1 | PC-PT | Host, default gateway = virtual IP `192.168.1.1` |

## Cabling

| Link | Device A | Interface A | Device B | Interface B | Cable type |
|---:|---|---|---|---|---|
| 1 | R1 | GigabitEthernet0/0 | SW1 | FastEthernet0/1 | Copper straight-through |
| 2 | R2 | GigabitEthernet0/0 | SW1 | FastEthernet0/2 | Copper straight-through |
| 3 | PC1 | FastEthernet0 | SW1 | FastEthernet0/3 | Copper straight-through |

## IP addressing

| Device / Interface | IP address | Mask | Gateway / Notes |
|---|---|---|---|
| R1 G0/0 | 192.168.1.2 | 255.255.255.0 | HSRP physical IP |
| R2 G0/0 | 192.168.1.3 | 255.255.255.0 | HSRP physical IP |
| HSRP group 1 virtual IP | 192.168.1.1 | 255.255.255.0 | Shared default gateway (no device owns it) |
| PC1 | 192.168.1.10 | 255.255.255.0 | Default gateway 192.168.1.1 |

## Initial Network state (snapshot 1 — for Activity Wizard)

- All devices powered on, ports connected, no HSRP configuration on R1 or R2.
- R1/R2 hostnames set (R1, R2); interfaces up (`no shutdown` may be left for the student) or left shut — be consistent.
- PC1: static 192.168.1.10 / 255.255.255.0 / gateway 192.168.1.1.
- Expected score in this state: **0%**.

## Answer Network (snapshot 2 — for Activity Wizard)

- Apply `R1.txt`, `R2.txt`, `SW1.txt`.
- `show standby brief` on R1: `Active`, group 1, priority 110, preempt, virtual IP 192.168.1.1.
- `show standby brief` on R2: `Standby`, group 1, priority 90, virtual IP 192.168.1.1.
- PC1 ping `192.168.1.1`, `192.168.1.2`, `192.168.1.3`: all succeed.
- Expected score in this state: **100%**.

## Failover test (manual, after scoring)

1. On R1: `interface GigabitEthernet0/0` → `shutdown`.
2. On R2: `show standby brief` must show **Active**.
3. On R2: `no shutdown` on R1 to restore, then confirm R1 preempts back to Active.
4. Do **not** test failover by shutting only an uplink: there is no uplink and no `standby track` in this lab.

## Screenshot

- Source: this folder (`TOPOLOGY.md` + `R1.txt` + `R2.txt` + `SW1.txt`), saved as `23-hsrp-standby.pka`
- Capture: `show standby brief` on R1 and R2 (side by side), save as `images/23-hsrp-standby.png`.
