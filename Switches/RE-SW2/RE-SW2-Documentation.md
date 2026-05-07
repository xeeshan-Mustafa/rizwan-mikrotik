# RE-SW2 — Documentation

## Device Overview

| Field         | Details                          |
|---------------|----------------------------------|
| Hostname      | RE-SW2                           |
| Model         | Cisco Catalyst WS-C3650-48PD     |
| IOS Version   | 16.3.7 (IOS-XE, Denali)          |
| Management IP | 10.1.5.3 (VLAN 1 DHCP)           |
| Serial Number | FDO2017Q15K                      |
| Base MAC      | 00:62:ec:58:a1:80                |
| Location      | Rizwan Enterprises               |
| Documented    | 2026-05-07                       |

---

## Access Credentials

| Field            | Value                                                        |
|------------------|--------------------------------------------------------------|
| Username         | incarnation                                                  |
| Privilege Level  | 15                                                           |
| Enable Password  | See Credentials.md                                           |
| SSH              | Enabled (SSHv2, port 22)                                     |
| SSH Hostkey      | SHA256:JuimATKDHIZqVVEtwE6/7VT18hKdb/sOhK+qP/PutzM          |

---

## VLANs

| VLAN | Name    | Subnet           | Purpose               |
|------|---------|------------------|-----------------------|
| 1    | default | 10.1.5.0/24      | Management / Main LAN |
| 101  | DVR     | 192.168.101.0/24 | DVR & IP Cameras      |
| 102  | Mobile  | 192.168.102.0/24 | Staff Mobile (cert WiFi) |
| 103  | Guest   | 192.168.103.0/24 | Guest WiFi (Hotspot)  |
| 104  | Device  | 192.168.104.0/24 | IoT / Devices         |

> VLANs sourced from MikroTik MK-R.E (he408g3dqqd.sn.mynetname.net)

---

## Spanning Tree

- Mode: **Rapid PVST+**
- PortFast configured per-port (see Security Policies)

---

## LACP / EtherChannel

| Port-channel  | Members              | Mode        | Trunk VLANs  |
|---------------|----------------------|-------------|--------------|
| Port-channel1 | Gi1/0/47, Gi1/0/48   | LACP Active | All (1–4094) |

> Uplink to MikroTik MK-R.E Bonding interface — both ports connected at 1Gbps.

---

## Port Assignments

### Access Ports

| Port(s)          | VLAN | Notes              |
|------------------|------|--------------------|
| Gi1/0/1–30       | 101  | DVR / IP Cameras   |
| Gi1/0/31–38      | 1    | Default / LAN      |

### Trunk Ports

| Port(s)          | Allowed VLANs | Notes                              |
|------------------|---------------|------------------------------------|
| Gi1/0/39–43      | All           | Unifi AP trunks                    |
| Gi1/0/44         | All           | MikroTik MK-R.E uplink (Trusted)   |
| Gi1/0/45–46      | All           | Unifi AP trunks                    |
| Gi1/0/47–48      | All           | LACP Po1 — MikroTik uplink         |
| Po1              | All           | LACP bundle (Gi1/0/47 + Gi1/0/48)  |

---

## VLAN Interface (Layer 3)

| Interface | IP Address         | Notes          |
|-----------|--------------------|----------------|
| VLAN 1    | DHCP (10.1.5.3)    | Management VLAN |

---

## Security Policies

### DHCP Snooping

| Setting       | Value                                                       |
|---------------|-------------------------------------------------------------|
| Status        | Enabled                                                     |
| VLANs         | 1, 101–104                                                  |
| Option 82     | Disabled (`no ip dhcp snooping information option`)         |
| Trusted Ports | Gi1/0/44, Gi1/0/47, Gi1/0/48, Po1                          |

> Option 82 disabled — MikroTik is the DHCP server and does not expect relay agent info.

---

### PortFast

| Ports                          | Mode           | Status                                |
|--------------------------------|----------------|---------------------------------------|
| Gi1/0/1–38 (access ports)      | portfast       | Enabled                               |
| Gi1/0/39–46 (AP trunks)        | portfast trunk | Enabled                               |
| Gi1/0/47–48 (LACP uplink)      | —              | Disabled — LACP must negotiate first  |

---

### BPDU Guard

| Ports                           | Status   | Reason                        |
|---------------------------------|----------|-------------------------------|
| Gi1/0/1–43 (access + AP trunks) | Enabled  | Rogue device / loop protection |
| Gi1/0/44 (MikroTik uplink)      | Disabled | MikroTik sends BPDUs          |
| Gi1/0/45–46 (AP trunks)         | Enabled  | AP ports                      |
| Gi1/0/47–48 (LACP uplink)       | Disabled | Switch uplink / LACP          |

> **Note:** If an AP port goes err-disabled, run `shutdown` / `no shutdown` on that port to recover. APs connected directly to trunk ports may send BPDUs — verify AP model behavior before enabling BPDU Guard on AP ports.

---

### Storm Control

| Ports                          | Broadcast | Multicast | Unicast | Action   |
|--------------------------------|-----------|-----------|---------|----------|
| Gi1/0/1–30 (DVR / Cameras)     | 20%       | 20%       | 20%     | Shutdown |
| Gi1/0/39–46 (AP trunks)        | 50%       | 50%       | 50%     | Trap     |
| Gi1/0/47–48 + Po1 (LACP uplink)| None      | None      | None    | —        |

> - Access ports (DVR/cameras): Shutdown immediately on flooding — rogue device protection
> - AP trunks: Trap only — legitimate traffic bursts can exceed threshold; shutdown would cause AP outages

---

### Connected Devices (Trunk Ports)

| Port      | Connected To                    | Type  |
|-----------|---------------------------------|-------|
| Gi1/0/39–43 | Unifi APs (pending assignment) | Trunk |
| Gi1/0/44  | MikroTik MK-R.E (ether7)        | Trunk |
| Gi1/0/45–46 | Unifi APs (pending assignment) | Trunk |
| Gi1/0/47  | MikroTik MK-R.E LACP Bonding    | Trunk |
| Gi1/0/48  | MikroTik MK-R.E LACP Bonding    | Trunk |

---

## SSH Connection Method

Connect using plink with SSH (IOS-XE 16.3.7 — modern crypto, no legacy flags needed):

### Show running-config
```
printf "terminal length 0\nshow running-config\n" | "C:\Program Files\PuTTY\plink.exe" -ssh -l incarnation -pw "<password>" 10.1.5.3 -P 22 -batch -hostkey "SHA256:JuimATKDHIZqVVEtwE6/7VT18hKdb/sOhK+qP/PutzM"
```

### Apply config changes
```
printf "terminal length 0\nconf t\n<commands>\nend\nwrite memory\n" | "C:\Program Files\PuTTY\plink.exe" -ssh -l incarnation -pw "<password>" 10.1.5.3 -P 22 -batch -hostkey "SHA256:JuimATKDHIZqVVEtwE6/7VT18hKdb/sOhK+qP/PutzM"
```

> Replace `<password>` with credentials from Credentials.md

---

## Backup

- Backup location: `D:\Documentation\The-Clients\Rizwan Enterprises\Switches\RE-SW2\`
- Restore method: Copy backup file to running-config via TFTP or paste via console

---

## IOS Upgrade (Pending)

| Field          | Details                                              |
|----------------|------------------------------------------------------|
| Current IOS    | 16.3.7 (Denali, Aug 2018)                            |
| Target IOS     | 16.12.x (Gibraltar — latest stable for WS-C3650)    |
| Image File     | `cat3k_caa-universalk9.16.12.xx.SPA.bin` (~400MB)   |
| Download       | Cisco CCO account required (SmartNet for FDO2017Q15K)|
| Transfer       | TFTP server or USB flash                             |
| Downtime       | ~5 minutes (switch reload)                          |
| Reason         | Security patches, modern SSH KEX (OpenSSH compatibility), 7 years of bug fixes |

### Upgrade Steps (when image is ready)
1. Place image on TFTP server or USB
2. Copy to switch flash: `copy tftp://x.x.x.x/cat3k_caa-universalk9.16.12.xx.SPA.bin flash:`
3. Verify MD5: `verify /md5 flash:cat3k_caa-universalk9.16.12.xx.SPA.bin`
4. Set boot variable: `boot system flash:packages.conf`
5. Install: `software install file flash:cat3k_caa-universalk9.16.12.xx.SPA.bin`
6. Reload: `reload`
7. Verify: `show version`

> **Status:** Pending — requires Cisco CCO download access

---

## Change Log

| Date       | Change |
|------------|--------|
| 2026-05-07 | Initial setup — VLANs 1/101/102/103/104, port assignments, LACP Po1, DHCP snooping, PortFast, BPDU Guard, Storm Control, SSH enabled |
