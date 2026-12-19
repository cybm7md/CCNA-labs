# 36 — NTP (Network Time Protocol) — New Lab

No dedicated `NTP.pkt` file exists in the source collection. Build this two-device topology in Packet Tracer from a blank file, then apply `R1.txt`.
Addresses and commands match `article.md` section 7.2.

## Devices

| Device | Packet Tracer model | Role |
|---|---|---|
| R1 | 1941 | NTP client (authenticated with key 10) |
| SRV1 | Server-PT | NTP server (Services > NTP enabled) |

## Cabling

| Link | Device A | Interface A | Device B | Interface B | Cable type |
|---:|---|---|---|---|---|
| 1 | R1 | GigabitEthernet0/0 | SRV1 | FastEthernet0 | Copper cross-over |

## IP addressing

| Device / Interface | IP address | Mask | Gateway / Notes |
|---|---|---|---|
| R1 G0/0 | 192.168.1.1 | 255.255.255.0 | NTP client source |
| SRV1 Fa0 | 192.168.1.3 | 255.255.255.0 | Default gateway 192.168.1.1; NTP server IP |

## SRV1 GUI setup (Packet Tracer — not CLI)

1. Click **SRV1** → **Desktop** → **IP Configuration**: IP `192.168.1.3`, mask `255.255.255.0`, gateway `192.168.1.1`, DNS `192.168.1.3`.
2. **Services** → **NTP**: turn **On**.
3. Set the server date and time (for example 10:00, 1 January 2026).
4. If your Packet Tracer version shows **NTP Authentication**: enable it, key `10`, password `Cisco123` (MD5), then **Add**. If the option is missing, leave authentication off and remove the three `ntp authentication-*` / `ntp trusted-key` lines from `R1.txt` plus `key 10` from `ntp server`.

## Initial Network state (snapshot 1 — for Activity Wizard)

- R1 G0/0 up with IP 192.168.1.1/24, **no NTP configuration**, wrong clock: `clock set 10:00:00 1 January 2026`.
- SRV1 IP configured, NTP service enabled and running.
- Expected score: **0%**.

## Answer Network (snapshot 2 — for Activity Wizard)

- Apply `R1.txt` (with or without the auth lines, matching your PT version).
- `show ntp associations`: server `192.168.1.3`, marked with `*` (synced), reachability `377`.
- `show ntp status`: `Clock is synchronized`.
- `show clock`: time matches the server.
- Expected score: **100%**.

## Screenshot

- Source: this folder (`TOPOLOGY.md` + `R1.txt`), saved as `36-ntp.pka`
- Capture: `show ntp associations` and `show clock` on R1, save as `images/36-ntp.png`.
