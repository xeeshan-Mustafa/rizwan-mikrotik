# MikroTik Guest Hotspot — Deployment Steps
**Client:** Rizwan Enterprises
**Created:** 2026-04-30
**Last Updated:** 2026-05-07
**Purpose:** Step-by-step deployment plan for User Manager based guest hotspot

---

## Phase 1 — Pre-Checks ✓ DONE

- [x] Router: RB3011UiAS, RouterOS 7.22.1
- [x] User Manager installed and active — cert: `userman-cert`
- [x] User Manager on same router (127.0.0.1)
- [x] WAN: ether1 — 202.142.148.206/30
- [x] Guest hotspot interface: `vlan-guest-103` (192.168.103.1/24)
- [x] Guest-Dhcp already running on vlan-guest-103
- [x] NAT masquerade on ether1 in place
- [x] Backup taken before hotspot changes

---

## Phase 2 — User Manager Preparation ✓ DONE

- [x] User Manager enabled — yes
- [x] Architecture confirmed — same router (127.0.0.1)
- [x] Certificate configured — `userman-cert`
- [x] Limitation `Guest-Limitation` exists — 1hr uptime, 2Mbps RX/TX
- [x] Unifi APs U2–U8 registered as RADIUS clients
- [x] Voucher limitations created — `lim-30m` (30m uptime), `lim-60m` (1h uptime), both at 2Mbps
- [x] Voucher profiles created — `voucher-30m`, `voucher-60m`

---

## Phase 3 — Hotspot Preparation ✓ DONE

- [x] Backup taken before changes
- [x] Hotspot server `guest-hotspot` created on `vlan-guest-103`
- [x] Hotspot profile `guest-hsprof` — `use-radius=yes`, `login-by=http-pap`
- [x] DHCP managed by `Guest-Dhcp` — hotspot set to `address-pool=none`
- [x] No local hotspot users — RADIUS (User Manager) is authoritative

---

## Phase 4 — RADIUS Configuration ✓ DONE

- [x] `service=wireless` RADIUS left untouched (cert WiFi still working)
- [x] Separate RADIUS entry added — `service=hotspot`, address=127.0.0.1, secret=RE@786*
- [x] `/radius incoming accept=yes` enabled
- [x] Authentication tested and confirmed working

---

## Phase 5 — Voucher Profiles ✓ DONE

- [x] Limitation `lim-30m` — uptime 30m, 2Mbps RX/TX
- [x] Limitation `lim-60m` — uptime 1h, 2Mbps RX/TX
- [x] Profile `voucher-30m` linked to `lim-30m`, shared-users=1
- [x] Profile `voucher-60m` linked to `lim-60m`, shared-users=1

---

## Phase 6 — Voucher Testing ✓ DONE

- [x] `30m` voucher created and tested — login confirmed
- [x] Guest redirected to captive portal on connect
- [x] Internet access granted after voucher login
- [x] Accounting updates visible in User Manager
- [x] Session disconnects after time consumed
- [x] Expired voucher cannot regain access
- [x] `60m` voucher tested — same behavior confirmed

---

## Phase 7 — Operational Handover ✓ DONE

- [x] Voucher naming scheme defined — `G30-XXXX` / `G60-XXXX`
- [x] Password style defined — 6-char alphanumeric random
- [x] Admin panel deployed at `http://135.181.5.168:8600/wifi-admin`
- [x] Admin panel generates vouchers via RouterOS REST API into User Manager
- [x] Operator workflow documented in Voucher-Workflow.md
- [x] System live and in production use

---

## Recommended Order of Work

1. Backup router
2. Verify User Manager
3. Configure RADIUS
4. Create `30m` and `60m` profiles
5. Create sample vouchers
6. Test expiry behavior
7. Finalize operator workflow
8. Move to production use
