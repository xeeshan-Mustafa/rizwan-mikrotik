# RE-SW1 — Documentation

## Device Overview

| Field         | Details                          |
|---------------|----------------------------------|
| Hostname      | RE-SW1                           |
| Model         | Cisco Catalyst WS-C3650-48PS     |
| IOS Version   | 16.12.12 (IOS-XE, Fuji)         |
| Management IP | 10.1.5.2 (VLAN 1 DHCP)          |
| Serial Number | FDO1812Q0RZ                      |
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
| SSH Hostkey      | SHA256:cMIqA+fAtEFUNoO1ZfeYp5wQkmfR/Mdgxo7BMdaEGvE          |

---

## VLANs

| VLAN | Name    | Subnet           | Purpose               |
|------|---------|------------------|-----------------------|
| 1    | default | 10.1.5.0/24      | Management / Main LAN |
| 101  | CAM     | 192.168.101.0/24 | DVR & IP Cameras      |
| 102  | MOBILE  | 192.168.102.0/24 | Staff Mobile (cert WiFi) |
| 103  | GUEST   | 192.168.103.0/24 | Guest WiFi (Hotspot)  |
| 104  | PRINTER | 192.168.104.0/24 | IoT / Printers / Devices |

> VLANs sourced from MikroTik MK-R.E (he408g3dqqd.sn.mynetname.net)

---

## Spanning Tree

- Mode: **Rapid PVST+**
- PortFast configured per-port (see Security Policies)

---

## LACP / EtherChannel

| Port-channel  | Members              | Mode        | Trunk VLANs  |
|---------------|----------------------|-------------|--------------|
| Port-channel1 | Gi3/0/47, Gi3/0/48   | LACP Active | All (1–4094) |

> Uplink to MikroTik MK-R.E Bonding interface — both ports connected at 1Gbps.

---

## Port Assignments

### Access Ports

| Port(s)          | VLAN | Description        |
|------------------|------|--------------------|
| Gi3/0/1–16       | 101  | DVR / IP Cameras   |
| Gi3/0/17–38      | 1    | PC / LAN Devices   |

### Trunk Ports

| Port(s)          | Allowed VLANs | Notes                              |
|------------------|---------------|------------------------------------|
| Gi3/0/39–46      | All           | Unifi AP trunks                    |
| Gi3/0/47–48      | All           | LACP Po1 — MikroTik uplink         |
| Po1              | All           | LACP bundle (Gi3/0/47 + Gi3/0/48)  |

---

## VLAN Interface (Layer 3)

| Interface | IP Address         | Notes          |
|-----------|--------------------|----------------|
| VLAN 1    | DHCP (10.1.5.2)    | Management VLAN |

---

## Security Policies

### DHCP Snooping

| Setting       | Value                                                       |
|---------------|-------------------------------------------------------------|
| Status        | Enabled                                                     |
| VLANs         | 1, 101–104                                                  |
| Option 82     | Disabled (`no ip dhcp snooping information option`)         |
| Trusted Ports | Gi3/0/47, Gi3/0/48, Po1                                     |

> Option 82 disabled — MikroTik is the DHCP server and does not expect relay agent info.

---

### PortFast

| Ports                          | Mode           | Status                                |
|--------------------------------|----------------|---------------------------------------|
| Gi3/0/1–38 (access ports)      | portfast       | Enabled                               |
| Gi3/0/39–46 (AP trunks)        | portfast trunk | Enabled                               |
| Gi3/0/47–48 (LACP uplink)      | —              | Disabled — LACP must negotiate first  |

---

### BPDU Guard

| Ports                           | Status   | Reason                        |
|---------------------------------|----------|-------------------------------|
| Gi3/0/1–38 (access ports)       | Enabled  | Rogue device / loop protection |
| Gi3/0/39–46 (AP trunks)         | Disabled | APs may send BPDUs — Trap mode only |
| Gi3/0/47–48 (LACP uplink)       | Disabled | Switch uplink / LACP          |

> **Note:** If an AP port goes err-disabled, run `shutdown` / `no shutdown` on that port to recover. APs connected directly to trunk ports may send BPDUs — verify AP model behavior before enabling BPDU Guard on AP ports.

---

### Storm Control

| Ports                          | Broadcast | Multicast | Unicast | Action   |
|--------------------------------|-----------|-----------|---------|----------|
| Gi3/0/1–16 (DVR / Cameras)     | 20%       | 20%       | 20%     | Shutdown |
| Gi3/0/17–38 (PC ports)         | None      | None      | None    | —        |
| Gi3/0/39–46 (AP trunks)        | 50%       | 50%       | 50%     | Trap     |
| Gi3/0/47–48 + Po1 (LACP uplink)| None      | None      | None    | —        |

> - DVR/camera ports: Shutdown on flooding — rogue device protection
> - AP trunks: Trap only — legitimate traffic bursts can exceed threshold
> - PC ports: No storm control — trusted internal devices

---

### Port Summary Table

| Ports         | VLAN | DHCP Snooping | BPDU Guard | Storm Control  | Mode   | Trust     |
|---------------|------|---------------|------------|----------------|--------|-----------|
| Gi3/0/1–16    | 101  | Untrusted     | Enabled    | 20% B/M/U Shutdown | Access | Untrusted |
| Gi3/0/17–38   | 1    | Untrusted     | Enabled    | None           | Access | Untrusted |
| Gi3/0/39–46   | All  | Untrusted     | Disabled   | 50% B/M/U Trap | Trunk  | Untrusted |
| Gi3/0/47–48   | All  | Trusted       | Disabled   | None           | Trunk  | Trusted   |
| Po1           | All  | Trusted       | —          | None           | Trunk  | Trusted   |

---

### Connected Devices (Trunk Ports)

| Port         | Connected To                    | Type  |
|--------------|---------------------------------|-------|
| Gi3/0/39–46  | Unifi APs (pending assignment)  | Trunk |
| Gi3/0/47     | MikroTik MK-R.E LACP Bonding    | Trunk |
| Gi3/0/48     | MikroTik MK-R.E LACP Bonding    | Trunk |

---

## SSH Connection Method

Connect using plink with SSH (IOS-XE 16.12.12 — modern crypto):

### Show running-config
```
printf "terminal length 0\nshow running-config\n" | "C:\Program Files\PuTTY\plink.exe" -ssh -l incarnation -pw "<password>" 10.1.5.2 -P 22 -batch -hostkey "SHA256:cMIqA+fAtEFUNoO1ZfeYp5wQkmfR/Mdgxo7BMdaEGvE"
```

### Apply config changes
```
printf "terminal length 0\nconf t\n<commands>\nend\nwrite memory\n" | "C:\Program Files\PuTTY\plink.exe" -ssh -l incarnation -pw "<password>" 10.1.5.2 -P 22 -batch -hostkey "SHA256:cMIqA+fAtEFUNoO1ZfeYp5wQkmfR/Mdgxo7BMdaEGvE"
```

> Replace `<password>` with credentials from Credentials.md

---

## Backup

- Backup location: `D:\Documentation\The-Clients\Rizwan Enterprises\Switches\RE-SW1\`
- Restore method: Copy backup file to running-config via TFTP or paste via console

---

## Change Log

| Date       | Change |
|------------|--------|
| 2026-05-07 | Initial setup — VLANs 1/101/102/103/104, port assignments, LACP Po1, DHCP snooping, PortFast, BPDU Guard, Storm Control, SSH enabled, renamed from SW-CORE |
