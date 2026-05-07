# MikroTik Guest Hotspot — User Manager Commands
**Client:** Rizwan Enterprises
**Created:** 2026-04-30
**Last Updated:** 2026-05-07
**Purpose:** Command reference for User Manager based voucher hotspot

---

## Important Note

These commands are a planning reference.
Actual commands may need adjustment depending on:
- RouterOS version
- whether User Manager is on same router or separate router
- actual interface names
- existing hotspot configuration

---

## 1. Backup First

```rsc
/system backup save name=pre-hotspot-usermanager
/export file=pre-hotspot-usermanager
```

---

## 2. Add RADIUS for Hotspot

⚠️ A `service=wireless` RADIUS entry already exists for certificate WiFi — do NOT modify or remove it.
Add a separate entry for hotspot only:

```rsc
/radius
add service=hotspot address=127.0.0.1 secret=RZ-Hotspot-Secret authentication-port=1812 accounting-port=1813
```

---

## 3. Enable Hotspot RADIUS Usage

Create a dedicated hotspot profile for the guest VLAN (do not modify the default profile):

```rsc
/ip hotspot profile
add name=guest-hsprof use-radius=yes login-by=HTTP-PAP html-directory=hotspot dns-name=wifi.rizwan.pk

/ip hotspot
add name=guest-hotspot interface=vlan-guest-103 profile=guest-hsprof address-pool=Guest-Pool
```

---

## 4. Enable Accounting / Interim Updates

```rsc
/radius incoming
set accept=yes
```

Operational requirement:
- hotspot should send accounting updates so User Manager can enforce time usage correctly

---

## 5. User Manager — Voucher Limitations and Profiles

Note: `Guest-Limitation` (1hr, 2Mbps) already exists — create additional voucher-specific limitations:

```rsc
/user-manager/limitation
add name=lim-30m uptime-limit=30m rate-limit-rx=2000000B rate-limit-tx=2000000B
add name=lim-60m uptime-limit=1h rate-limit-rx=2000000B rate-limit-tx=2000000B
```

Create profiles and link to limitations:
```rsc
/user-manager/profile
add name=voucher-30m
add name=voucher-60m

/user-manager/profile-limitation
add profile=voucher-30m limitation=lim-30m
add profile=voucher-60m limitation=lim-60m
```

---

## 6. Voucher Naming Standard

Examples:
- `G30-0001`
- `G30-0002`
- `G60-0001`
- `G60-0002`

Password examples:
- `A7K29P`
- `M4Q8TZ`
- `RZ6012`

---

## 7. Sample Voucher Records

Conceptual examples only:

- Username: `G30-0001`
- Password: `A7K29P`
- Profile: `voucher-30m`

- Username: `G60-0001`
- Password: `RZ6012`
- Profile: `voucher-60m`

---

## 8. Test Checklist

After configuration:
1. Create sample `30m` user
2. Log in through hotspot
3. Confirm access granted
4. Confirm accounting entries update
5. Confirm user disconnects after time is consumed
6. Confirm new voucher is required for more time
