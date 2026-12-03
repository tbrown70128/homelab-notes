# Homelab log

Maintenance notes for my home server (an old ASUS laptop running Ubuntu, Docker and a Home Assistant VM) and a Raspberry Pi 4 that runs the second Pi-hole and keeps a copy of the backups. Newest first.

| Date | What happened |
|---|---|
| [2026-12-03](logs/2026-12-03.md) | Router stopped giving out DHCP addresses; the server lost its address and netwatch rebooted it twice; the server now has a static address; netwatch renews the DHCP lease instead of rebooting when the adapter is fine |
| [2026-11-29](logs/2026-11-29.md) | Quiet night: temperatures normal, no Wi-Fi card errors since switching it off; old logs deleted (3.9 GB to 1.2 GB) |
| [2026-11-28](logs/2026-11-28.md) | Server overheated and powered off (stuck Nextcloud job); temperature alerts; automatic power-on after a sudden power-off; hardware watchdog; down and internet-outage alerts from the Pi and healthchecks.io; afternoon freeze: unused Wi-Fi card switched off, reboot on kernel lockup (the hardware watchdog doesn't work) |
| [2026-11-26](logs/2026-11-26.md) | Overnight crash; Tailscale failover through the Pi; automatic power-on after power cuts (Wake-on-LAN didn't work, the clock alarm did); network watchdog |
| [2026-11-25](logs/2026-11-25.md) | Swap alert; worn-out boot SSD replaced; all-in-one repair; Pi updates; a second copy of every backup |

## Scripts

| Script | What it does |
|---|---|
| [`scripts/power-guard`](scripts/power-guard) | Shuts the laptop down at low battery with a clock alarm set, and keeps it off until wall power returns |
| [`scripts/netwatch`](scripts/netwatch) | Resets the network adapter, then reboots, when the router is unreachable; renews the DHCP lease instead when the adapter is fine but there's no address; never reboots for an ISP outage |
| [`scripts/heat-alert`](scripts/heat-alert) | Discord alert when the CPU runs hot, naming the top CPU users; clean shutdown at 98°C |
| [`scripts/wake-arm`](scripts/wake-arm) | Rolling clock alarm so the server powers itself back on ~10 min after a sudden power-off; deliberate shutdowns stay off; stops after 3 in 6 hours |
| [`scripts/disable-wifi-card`](scripts/disable-wifi-card) | Takes the unused Wi-Fi card off the PCIe bus at boot (suspected cause of freezes); driver blacklist in [`modprobe.d-disable-wifi-rtw88.conf`](scripts/modprobe.d-disable-wifi-rtw88.conf) |
| [`scripts/sysctl.d-90-lockup-reboot.conf`](scripts/sysctl.d-90-lockup-reboot.conf) | Makes the kernel reboot itself 10 s after a crash or lockup |
| [`scripts/server-watch`](scripts/server-watch) | Runs on the Pi: Discord alerts when the server goes down or comes back, and reports internet outages (with any missed alerts) once the connection returns |
| [`scripts/netplan-br0-static.yaml.example`](scripts/netplan-br0-static.yaml.example) | Static address for the server's network bridge, so it doesn't depend on the router's DHCP |

The systemd units are in [`scripts/systemd/`](scripts/systemd/) (the Pi's user units in [`scripts/systemd/user/`](scripts/systemd/user/)). Config files with webhooks and ping URLs are kept off GitHub; the `*.conf.example` files show their format.
