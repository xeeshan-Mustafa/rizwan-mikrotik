# MikroTik Guest Hotspot — Project Design
**Client:** Rizwan Enterprises
**Project Type:** Time-Limited Guest WiFi / Voucher Management
**Created:** 2026-04-30
**Last Updated:** 2026-05-07
**Status:** Complete — Certificate WiFi Active, Guest Hotspot Live

---

## Router Details

| Item | Detail |
|---|---|
| Model | RB3011UiAS |
| RouterOS | 7.22.1 (stable) |
| Identity | MK-R.E |
| Cloud Address | he408g3dqqd.sn.mynetname.net |
| SSH Port | 2400 |
| WAN | ether1 — 202.142.148.206/30 (static) |

---

## Current Network Topology

| Interface | Subnet | Purpose | DHCP |
|---|---|---|---|
| Lan-Bridge | 10.1.5.1/24 | Main LAN | Lan-Dhcp |
| vlan-dvr-101 | 192.168.101.1/24 | DVR / Cameras | Dvr-Dhcp |
| vlan-mobile-102 | 192.168.102.1/24 | Staff Mobile (cert WiFi) | Mobile-Dhcp |
| vlan-guest-103 | 192.168.103.1/24 | Guest WiFi — Hotspot target | Guest-Dhcp ✓ |
| vlan-Device | 192.168.104.1/24 | IoT / Devices | Device-Dhcp |
| ether1 | 202.142.148.206/30 | WAN (static) | — |
| zerotier1 | 192.168.53.3/24 | ZeroTier overlay | — |
| l2tp-RZ-01 | — | L2TP tunnel | — |

---

## What Is Already Working

- Certificate-based WPA2-Enterprise (802.1X) via User Manager — **63 staff users active**
- All staff users MAC-bound, assigned to VLAN 102 via RADIUS attributes
- Unifi APs U2–U8 (10.1.5.2–10.1.5.8) registered as RADIUS clients in User Manager
- User Manager limitation `Guest-Limitation` already created: **1hr uptime, 2 Mbps**
- `vlan-guest-103` fully set up at network level with DHCP pool ready
- User Manager certificate: `userman-cert`

---

## What Is Pending (Guest Hotspot)

- Hotspot server on `vlan-guest-103` — not yet created
- Hotspot profile `use-radius=yes` — not yet set
- RADIUS `service=hotspot` entry — not yet added (only `service=wireless` exists)
- Voucher profiles/limitations in User Manager — not yet created
- Voucher generation workflow — not yet operational

---

## Objective

Build and deploy a MikroTik guest hotspot system where internet users log in using generated voucher usernames and passwords.

The system will use:
- MikroTik Hotspot for captive portal login
- MikroTik User Manager for voucher storage and RADIUS authentication
- multiple timed voucher profiles such as `30m` and `60m`

Each voucher user should:
- get internet access for a fixed purchased time
- be disconnected automatically when the time is consumed
- have credentials that expire for further usage after the allowed time is used
- require a new voucher username/password for additional time

---

## Confirmed Requirements

1. Authentication method: MikroTik Hotspot via RADIUS
2. Voucher source: MikroTik User Manager
3. Voucher model: Username and password based guest access
4. Expiry behavior: Session must end automatically after purchased time
5. Reuse behavior: Expired credentials must not provide more access time
6. Renewal behavior: New time requires a new username and password
7. Profiles needed initially:
   - 30 Minutes
   - 60 Minutes
8. Deployment approach:
   - First create project and documentation
   - Then deploy on MikroTik

---

## Architecture Overview

### Core Design
The design will use one of the following models:

1. User Manager on the same MikroTik that runs Hotspot
2. User Manager on a separate MikroTik, with the hotspot router acting as RADIUS client

For both cases:
- vouchers are created in **User Manager**
- hotspot login requests are authenticated through **RADIUS**
- User Manager profiles control time limits
- hotspot router disconnects users when limits are reached

### Main Components
- **Hotspot Router**: Presents captive portal and enforces user sessions
- **User Manager**: Stores voucher users, profiles, limitations, and accounting
- **Voucher Profiles**: `30m`, `60m`, and future plans
- **Operator Workflow**: Generate voucher, sell voucher, user logs in, voucher expires

---

## Functional Scope

### Phase 1 — User Manager Setup
Configure MikroTik User Manager with:
- customer/subscriber structure as needed
- RADIUS integration for hotspot authentication
- accounting/interim updates enabled
- time-based limitations for voucher plans

### Phase 2 — Voucher Profiles
Create multiple User Manager profiles such as:
- `voucher-30m`
- `voucher-60m`

Each profile will enforce:
- uptime limit
- shared-user policy
- first-login based activation if required
- optional rate limits later if needed

### Phase 3 — Voucher Generation
Create User Manager users as vouchers.

Examples:
- `G30-0001`
- `G30-0002`
- `G60-0001`
- `G60-0002`

Each voucher will have:
- username
- password
- assigned User Manager profile
- optional comment or batch number
- optional generated print/export record later

### Phase 4 — Expiry Logic
When a voucher user reaches the allowed time:
- active hotspot session disconnects
- further use of the same voucher is denied or exhausted by policy
- a new voucher must be issued for more time

### Phase 5 — Operations Workflow
Typical workflow:
1. Operator selects voucher duration
2. Operator generates new User Manager voucher
3. Username/password is given or printed
4. Guest logs in through hotspot page
5. Timer starts according to User Manager profile policy
6. User disconnects when time is consumed
7. Operator issues a new voucher if more access is needed

---

## Recommended User Manager Design

### Voucher Profiles
Initial profiles:
- `voucher-30m`
- `voucher-60m`

### Limitations
Recommended limitations:
- `lim-30m` with `uptime-limit=30m`
- `lim-60m` with `uptime-limit=1h`

Recommended shared-user rule:
- `shared-users=1`

Recommended operational behavior:
- voucher starts on first login
- user cannot continue using expired voucher beyond purchased time

### RADIUS Requirements
Hotspot router should be configured as RADIUS client for:
- authentication
- accounting
- interim updates

This is important because User Manager uses accounting updates to enforce time and disconnect behavior properly.

---

## Voucher Generation Location

**Vouchers will be generated in User Manager.**

That means:
- usernames/passwords are stored in User Manager users
- hotspot router does not need local `/ip hotspot user` accounts for voucher handling
- hotspot router asks User Manager over RADIUS whether voucher login is valid

Voucher generation can later be done in 3 ways:
1. manually in User Manager
2. via MikroTik script
3. via external panel or API-driven tool

For this project, recommended phased approach:
- start with manual or script-based generation in User Manager
- add printing or automation later if needed

---

## Example Logical Design

### User Manager Limitations / Profiles
Conceptual design:
- Limitation `lim-30m` -> uptime `30m`
- Limitation `lim-60m` -> uptime `1h`
- Profile `voucher-30m` -> linked to `lim-30m`
- Profile `voucher-60m` -> linked to `lim-60m`

### Voucher Users
Examples:
- `G30-0001 / A7K29P`
- `G30-0002 / M4Q8TZ`
- `G60-0001 / RZ6012`

---

## Naming Convention

Recommended usernames:
- `G30-0001`, `G30-0002`, `G30-0003`
- `G60-0001`, `G60-0002`, `G60-0003`

Recommended password style:
- short but non-trivial random passwords
- readable for staff and guests

Examples:
- `A7K29P`
- `M4Q8TZ`
- `RZ6012`

---

## Business Rules

1. One voucher equals one purchased time block.
2. New time should normally be issued as a new voucher.
3. Shared use should be restricted to one user/device unless client asks otherwise.
4. Hotspot router should rely on User Manager, not local hotspot user storage, for voucher authentication.
5. Batch printing and QR vouchers are out of scope for first deployment unless added later.

---

## Future Enhancements

Possible later additions:
- batch voucher generation script
- printable voucher slips
- QR code vouchers
- separate plans for `30m`, `60m`, `120m`, daily, weekly
- sold / unused / active / expired reporting
- operator panel for voucher creation
- voucher batch numbering
- automatic cleanup/archive of expired vouchers

---

## Deployment Checklist

- [x] MikroTik router model — RB3011UiAS
- [x] RouterOS version — 7.22.1
- [x] User Manager installed and enabled — yes, with cert `userman-cert`
- [x] User Manager on same router — confirmed
- [x] Hotspot interface — `vlan-guest-103` (192.168.103.1/24)
- [x] DHCP for guest VLAN — `Guest-Dhcp` already running
- [x] Hotspot server `guest-hotspot` created on `vlan-guest-103`
- [x] Hotspot profile `guest-hsprof` configured with `use-radius=yes`
- [x] RADIUS `service=hotspot` added — 127.0.0.1, secret=RE@786*
- [x] Voucher profiles/limitations created — `voucher-30m`, `voucher-60m`
- [ ] Captive portal branding (Rizwan Enterprises) — future enhancement
- [x] Voucher generation workflow tested — admin panel live at payroll URL

---

## Next Build Plan

1. ~~Gather MikroTik access and hotspot status~~ ✓
2. ~~Confirm where User Manager will run~~ ✓ (same router)
3. ~~Confirm exact voucher profiles required~~ ✓ (30m, 60m)
4. ~~Confirm guest VLAN and DHCP~~ ✓ (vlan-guest-103, Guest-Dhcp ready)
5. ~~Add RADIUS `service=hotspot` entry pointing to 127.0.0.1~~ ✓
6. ~~Create hotspot server on `vlan-guest-103` with `use-radius=yes`~~ ✓
7. ~~Create voucher limitations and profiles in User Manager~~ ✓
8. ~~Test `30m` voucher expiry behavior~~ ✓
9. ~~Test `60m` voucher expiry behavior~~ ✓
10. ~~Document operator workflow and deploy~~ ✓

---

## Current Agreed Profiles

| Profile | Duration | Voucher Source | Expiry Behavior |
|---|---:|---|---|
| `voucher-30m` | 30 minutes | User Manager | Disconnect after 30m and require new voucher |
| `voucher-60m` | 60 minutes | User Manager | Disconnect after 60m and require new voucher |

---

## Implementation Direction

The project will proceed as:
- **User Manager based voucher system**
- **Hotspot login through RADIUS**
- **Voucher generation inside User Manager**
- **Multiple time plans starting with 30m and 60m**

---

## Admin Panel

Voucher generation is handled via a browser-based admin panel:

- **URL:** `http://135.181.5.168:8600/wifi-admin`
- **Access:** Any PC on the LAN
- **Login:** MikroTik admin credentials + Router IP (default: 10.1.5.1)
- **Function:** Generates G30-XXXX / G60-XXXX vouchers directly into User Manager via RouterOS REST API
- **File:** `wifi-admin.html` on Rizwan Payroll VPS at `/Rizwan-Payroll/wifi-admin.html`

---

*Deployment complete as of 2026-05-07.*
