# Week 18 – Compilation of Laboratory Activities

**Course:** IT 123 – System Administration and Maintenance
**Students:** Paulina C. Dela Cruz & Ella Mae R. Dolon
**School:** Bicol University Polangui Campus

This page brings together every lab activity in this repository, from Week 1 onward. Each section links to the folder that holds the full notes, screenshots or lab report.

---

## Week 1 – Environment Setup
📁 [Week1](../Week1)

Set up the lab environment and the repository. `setup_test.txt` confirms the setup is done.

---

## Week 2 – Ubuntu Server VM Installation
📁 [Week2](../Week2)

- Created a VirtualBox VM called `Ubuntu_Server` running Ubuntu Server 22.04 LTS (64-bit), with 2048 MB RAM, 2 vCPUs and a 30 GB dynamically allocated VDI disk.
- Installed the OS with the user `sysad` and OpenSSH Server turned on.
- Checked connectivity over NAT (`10.0.2.15`) and took the snapshot **Clean Install – Ubuntu Server**.

---

## Week 3 – Linux User and Group Management
📁 [Week3](../Week3)

- Created the user `student2` and the group `labusers`. The shared `/labdata` folder was tested at `770` (allowed) and at `750` (denied).
- Created the groups `facultygrp` and `studentgrp` with the users `faculty2` and `student4`.
  - `/facultydata` is `root:facultygrp` with `770`, so faculty can read and write.
  - `/studentdata` is `root:studentgrp` with `750`, so students can only read.
- Checked each account's access. Faculty could write to their folder, students could only read theirs, and every other access was denied.

```bash
sudo adduser student2
sudo groupadd labusers
sudo usermod -aG labusers student2
sudo chown root:labusers /labdata
sudo chmod 770 /labdata
```

---

## Week 4 – File Systems and Storage Management
📁 [Week4](../Week4) (the report header says "Week 5")

- Partitioned and formatted `/dev/sdb1` as **ext4** and mounted it at `/mnt/data`.
- Gave `/mnt/data` to `facultygrp` with `770` (`drwxrwx---`).
- Checked access: `faculty2` was allowed and `student4` was denied.
- Reflection: standard permissions allow only one owning group, so POSIX ACLs (`setfacl` / `getfacl`) were used to give faculty read-write and students read-only access to the same folder.

---

## Week 6 – Network Configuration and Management
📁 [Week6](../Week6)

- Set up a VirtualBox NAT Network `LabNetwork` (192.168.1.0/24, DHCP).
- Checked the network with `ip a`, `ip route` and `/etc/resolv.conf`.
- Set a static IP in Netplan (`192.168.1.100/24`, gateway `192.168.1.1`, DNS `8.8.8.8`/`8.8.4.4`), then switched back to DHCP (`192.168.1.4`).
- Tested the network with `ping`, `traceroute`, `nslookup` and `ss -tuln`.
- Server_A (static `192.168.1.150`) and Server_B (linked clone, DHCP) reached each other and the internet with 0% packet loss.

---

## Week 7 – Configuring and Securing Network Services
📁 [Week7](../Week7)

- **DNS (BIND9):** Created the `example.local` zone. `www.example.local` resolves to `192.168.1.150`.
- **DHCP:** `isc-dhcp-server` runs on `enp0s3` and leases `192.168.1.169–170`.
- **HTTP:** Apache2 answers `HTTP/1.1 200 OK`.
- **FTP:** vsftpd has uploads turned on, and login as `sysadmin` worked.
- **Security:** FTP is bound to `192.168.1.150`. ufw allows 22, 53, 80, 21 and 67.
- **Exercise:** Added the `company.local` zone and an Apache intranet welcome page.

---

## Week 10 – Firewall and VPN Configuration (Windows OS)
📁 [Week10](../Week10)

- **Firewall:** Created an inbound *Allow HTTP* rule (TCP 80) and an outbound *Block HTTP Outbound* rule. With the block on, `httpforever.com` failed with `ERR_NETWORK_ACCESS_DENIED`. With it off, the page loaded again.
- **VPN:** Added a built-in `Example VPN` profile (L2TP/IPsec with PSK) to `public-vpn-65.opengw.net`.
- **Testing:** The public IP changed from `136.158.100.46` (PH) to `219.100.37.243` (JP) while connected and went back after disconnecting.

---

## Skills covered
| Area | Topics |
|---|---|
| Virtualization | VirtualBox VMs, snapshots, NAT networks, linked clones |
| Linux administration | Users, groups, permissions, ACLs, partitioning, mounting |
| Networking | Netplan static and DHCP addressing, routing, DNS lookups, diagnostics |
| Network services | BIND9 DNS, ISC DHCP, Apache2 HTTP, vsftpd FTP |
| Security | ufw, Windows Defender Firewall rules, VPN (L2TP/IPsec) |
