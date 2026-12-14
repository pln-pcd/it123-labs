# Week 7 – Configuring and Securing Network Services

**Lab report:** [DelaCruz_Dolon_Lab_Week7_1.pdf](<DelaCruz_Dolon_Lab_Week7 1.pdf>)

## Summary
| Part | Service | What was done |
|---|---|---|
| 1 | DNS (BIND9) | Created the `example.local` zone. `www.example.local` resolves to `192.168.1.150` |
| 2 | DHCP (isc-dhcp-server) | Bound to `enp0s3`. Leases `192.168.1.169–170` on 192.168.1.0/24 |
| 3 | HTTP (Apache2) | Installed it and confirmed `HTTP/1.1 200 OK` with `curl -I` |
| 4 | FTP (vsftpd) | Turned on `write_enable=YES` and logged in as `sysadmin` (230 Login successful) |
| 5 | Securing | `listen_address=192.168.1.150` for FTP. ufw allows 22, 53, 80, 21 and 67 |
| 6 | Exercise | Added the `company.local` zone and an intranet welcome page on Apache |

## Key commands
```bash
sudo nano /etc/bind/named.conf.local
sudo systemctl restart named
nslookup www.example.local 127.0.0.1
sudo apt install isc-dhcp-server apache2 vsftpd ftp -y
sudo systemctl restart isc-dhcp-server vsftpd
curl -I http://192.168.1.150
sudo ufw enable && sudo ufw status
```
