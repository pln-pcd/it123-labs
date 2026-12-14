# Week 6 – Network Configuration and Management

**Lab report:** [DelaCruz_Dolon_Lab_Week6_1_1.pdf](<DelaCruz_Dolon_Lab_Week6 1 1.pdf>)

## Summary
- Set up a VirtualBox NAT Network named `LabNetwork` (192.168.1.0/24, DHCP on) and attached `Ubuntu_Server` to it.
- Checked the current network settings with `ip a`, `ip route` and `/etc/resolv.conf`.
- Set a static IP in Netplan (`192.168.1.100/24`, gateway `192.168.1.1`, DNS `8.8.8.8`/`8.8.4.4`), then switched back to DHCP (lease `192.168.1.4/24`).
- Tested the network with `ping`, `traceroute`, `nslookup` and `ss -tuln`.
- Gave Server_A a static IP (`192.168.1.150`), made Server_B as a linked clone running DHCP, and confirmed the two VMs could reach each other and the internet with 0% packet loss.

## Key commands
```bash
ip a
ip route
cat /etc/resolv.conf
sudo nano /etc/netplan/00-installer-config.yaml
sudo netplan apply
ping -c 4 192.168.1.1
traceroute google.com
nslookup google.com
ss -tuln
```
