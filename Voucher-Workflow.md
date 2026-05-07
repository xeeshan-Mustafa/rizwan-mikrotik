# MikroTik Guest Hotspot — Voucher Workflow
**Client:** Rizwan Enterprises
**Created:** 2026-04-30
**Last Updated:** 2026-05-07
**Purpose:** Simple operating procedure for guest voucher issuance
**Note:** Guest hotspot will run on `vlan-guest-103` (192.168.103.1/24) — separate from staff WiFi

---

## Daily Workflow

### Operator Steps

1. Decide required guest plan:
   - `30 Minutes`
   - `60 Minutes`
2. Create new voucher in User Manager
3. Assign correct profile:
   - `voucher-30m`
   - `voucher-60m`
4. Give username/password to guest
5. Guest logs in through hotspot portal
6. Voucher expires after used time ends
7. If guest wants more time, create a new voucher

---

## Rules

- One voucher = one time package
- Do not reuse expired voucher for additional sale
- Keep shared-users as `1` unless business rule changes
- New time should normally mean new voucher

---

## Example Sale Scenarios

### 30 Minute Sale
- Username: `G30-0007`
- Password: `A7K29P`
- Profile: `voucher-30m`

### 60 Minute Sale
- Username: `G60-0011`
- Password: `RZ6012`
- Profile: `voucher-60m`

---

## Suggested Register Format

Track vouchers in a notebook or sheet with:
- date
- username
- profile
- password
- issued by
- sold / unused / expired

---

## Later Automation Options

Possible improvements later:
- auto-generate voucher usernames
- printable slips
- QR login codes
- sold voucher report
- expired voucher cleanup
