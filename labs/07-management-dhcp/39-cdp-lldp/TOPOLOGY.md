# 39 — CDP and LLDP — New Lab

No dedicated CDP/LLDP `.pkt` file exists in the source collection. Build this three-device topology in Packet Tracer from a blank file, then apply `R1.txt`, `R2.txt` and `SW1.txt`.

## Devices

| Device | Packet Tracer model | Role |
|---|---|---|
| R1 | 1941 | Neighbor 1 (Cisco, CDP enabled by default) |
| R2 | 1941 | Neighbor 2 |
| SW1 | 2960-24TT | Shared switch (Cisco) |

## Cabling

| Link | Device A | Interface A | Device B | Interface B | Cable type |
|---:|---|---|---|---|---|
| 1 | R1 | GigabitEthernet0/0 | SW1 | FastEthernet0/1 | Copper straight-through |
| 2 | R2 | GigabitEthernet0/0 | SW1 | FastEthernet0/2 | Copper straight-through |

## IP addressing

| Device / Interface | IP address | Mask | Notes |
|---|---|---|---|
| R1 G0/0 | 192.168.1.1 | 255.255.255.0 | CDP/LLDP only — no routing needed |
| R2 G0/0 | 192.168.1.2 | 255.255.255.0 | CDP/LLDP only — no routing needed |
| SW1 | — | — | Layer 2 only, no management IP required |

## PT support note

- Packet Tracer 2960 supports `show cdp neighbors`; `lldp run` / `show lldp neighbors` may not be available on very old Packet Tracer versions. On routers (1941), `lldp run` is supported in current PT. If LLDP is unavailable on SW1, run `lldp run` on R1 and R2 only and capture the CDP screenshot from SW1.
- If `lldp run` is rejected, skip it on that device; do not fake the output.

## Initial Network state (snapshot 1 — for Activity Wizard)

- All devices powered on with the IPs above; hostnames set (R1, R2, SW1); no `lldp run` configured.
- Expected score: **0%**.

## Answer Network (snapshot 2 — for Activity Wizard)

- Apply `R1.txt`, `R2.txt`, `SW1.txt`.
- On SW1: `show cdp neighbors` lists R1 on `Gig0/0` → local `Fa0/1` and R2 on `Gig0/0` → local `Fa0/2`.
- On SW1: `show lldp neighbors` (if supported) lists the same neighbors.
- Expected score: **100%**.

## Screenshot

- Source: this folder (`TOPOLOGY.md` + `R1.txt` + `R2.txt` + `SW1.txt`), saved as `39-cdp-lldp.pka`
- Capture: `show cdp neighbors` on SW1 (plus `show lldp neighbors` if supported), save as `images/39-cdp-lldp.png`.
