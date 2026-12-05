# Homelab

TX3 Mini (Amlogic S905W, Armbian) running as the household PPPoE router, CAKE/eBPF QoS box, and self-hosted app server.

## Projects

- [tx3-home-router](https://github.com/Ananas0dev/tx3-home-router) — PPPoE, nftables, CAKE SQM, behavioral UDP eBPF classifier, USB Ethernet patches
- [continuous-calendar](https://github.com/Ananas0dev/continuous-calendar) — Self-hosted Arabic/English continuous calendar (Node.js + vanilla JS)
- [lan-share](https://github.com/Ananas0dev/lan-share) — Local network file/text inbox and streaming direct relay (Python)

## Layout

- `nginx/homelab.conf` — Reverse proxy routing `/calendar/`, `/api/`, and `/share/` over HTTPS
- `systemd/` — Active systemd service units running on the TX3 Mini
