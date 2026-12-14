# Week 10 – Firewall and VPN Configuration (Windows OS)

**Lab report:** [DelaCruz_Dolon_Lab_Week10_2.pdf](<DelaCruz_Dolon_Lab_Week10 2.pdf>)

## Summary
- **Task 1, Windows Firewall:** In Windows Defender Firewall with Advanced Security, created an inbound **Allow HTTP** rule (TCP 80) and an outbound **Block HTTP Outbound** rule (remote port 80). With the block rule on, `http://httpforever.com/` failed with `ERR_NETWORK_ACCESS_DENIED`. With it off, the page loaded again.
- **Task 2, Windows VPN:** Added a built-in VPN profile called `Example VPN` (L2TP/IPsec with pre-shared key) to `public-vpn-65.opengw.net`.
- **Task 3, Testing:** The public IP was `136.158.100.46` (Philippines) before connecting, `219.100.37.243` (Japan, SoftEther) while connected, and `136.158.100.46` again after disconnecting.
