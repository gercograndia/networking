## 1. Pre-flight

- [ ] 1.1 Take a named OPNsense configuration backup (single-click full-config revert point) before making any changes.
- [ ] 1.2 Operator: re-check Services → ISC DHCPv4 for all 5 interfaces (LAN, 10_USER, 20_IOT, 30_GUEST, 40_MNGT) against the pool-range/reservation table in design.md Context, to close the lease-table blind spot noted in Risks.
- [ ] 1.3 Operator: re-check Services → ISC DHCPv6 for all 5 interfaces against the range/PD/reservation table in design.md Context, and visually scan for any relay agent, failover, or other ISC-adjacent config not yet captured.

## 2. Configure dnsmasq DHCPv4 (while disabled)

- [ ] 2.1 Enable the dnsmasq service in a disabled/stopped state (config only, no start) so ISC keeps serving clients uninterrupted.
- [ ] 2.2 Configure DHCPv4 range on LAN: 192.168.1.10–192.168.1.200.
- [ ] 2.3 Configure DHCPv4 range on 10_USER: 192.168.10.10–192.168.10.200.
- [ ] 2.4 Configure DHCPv4 range on 20_IOT: 192.168.20.10–192.168.20.200.
- [ ] 2.5 Configure DHCPv4 range on 30_GUEST: 192.168.30.10–192.168.30.200.
- [ ] 2.6 Configure DHCPv4 range on 40_MNGT: 192.168.40.100–192.168.40.200.
- [ ] 2.7 Add the 9 LAN static DHCPv4 reservations (MAC → IP → hostname): u6-ap-meterkast 60:22:32:e8:73:f7 → 192.168.1.5; u6-ap-overloop 60:22:32:e8:5a:ef → 192.168.1.6; u-ap-overkapping f4:e2:c6:16:95:7b → 192.168.1.7; qnap 00:08:9b:cc:6a:a3 → 192.168.1.50; canon-werkkamer f4:a9:97:d1:6a:a3 → 192.168.1.200; pi dc:a6:32:0c:46:6e → 192.168.1.201; protectli 00:e0:67:2f:f3:28 → 192.168.1.202 (admin tools host — verify carefully); energymanager b8:d8:12:a1:d9:df → 192.168.1.203; pi5 88:a2:9e:07:25:e2 → 192.168.1.204.
- [ ] 2.8 Confirm no DHCPv4 options (DNS/gateway/domain/NTP) are set beyond OPNsense interface defaults, on any of the 5 interfaces.

## 3. Configure dnsmasq DHCPv6 (while disabled)

- [ ] 3.1 Configure DHCPv6 range on LAN: ::1000–::2000 (no Prefix Delegation).
- [ ] 3.2 Configure DHCPv6 range on 10_USER: ::1000–::2000 (no Prefix Delegation).
- [ ] 3.3 Configure DHCPv6 range on 20_IOT: ::1000–::2000 (no Prefix Delegation).
- [ ] 3.4 Configure DHCPv6 range on 30_GUEST: ::1000–::2000 (no Prefix Delegation).
- [ ] 3.5 Configure DHCPv6 range on 40_MNGT: ::1000–::2000 (no Prefix Delegation).
- [ ] 3.6 Add the 2 LAN static DHCPv6 reservations (DUID → note): "Protectli Vault host" 00:02:00:00:ab:11:1e:22:ab:45:60:71:f9:0f (same host as the DHCPv4 protectli reservation — verify carefully); "Wired connection to Raspberry Pi" 00:01:00:01:2b:e4:8e:09:dc:a6:32:0c:46:6f.
- [ ] 3.7 Confirm dnsmasq's Router Advertisement / RA-sending toggle is left OFF on all 5 interfaces (radvd stays sole RA source).
- [ ] 3.8 Confirm no DHCPv6 options are set beyond OPNsense interface defaults, on any of the 5 interfaces.

## 4. Cutover preparation

- [ ] 4.1 Shorten ISC dhcpd (DHCPv4) lease time on all 5 interfaces to a short window (e.g. 5–10 minutes).
- [ ] 4.2 Shorten ISC dhcpd6 (DHCPv6) lease time on all 5 interfaces to a short window (e.g. 5–10 minutes).
- [ ] 4.3 Wait out one lease cycle (or confirm via lease table that short lease times have taken effect) before proceeding to cutover.

## 5. Cutover

- [ ] 5.1 Disable ISC dhcpd (DHCPv4) on all 5 interfaces.
- [ ] 5.2 Disable ISC dhcpd6 (DHCPv6) on all 5 interfaces.
- [ ] 5.3 Enable dnsmasq DHCPv4 + DHCPv6 service (all 5 interfaces).
- [ ] 5.4 Confirm dnsmasq starts cleanly with no port-bind errors or other failures in the system log.

## 6. Immediate validation

- [ ] 6.1 Confirm all 9 LAN DHCPv4 static reservations resolve to their expected IPs (special attention to protectli → 192.168.1.202).
- [ ] 6.2 Confirm both LAN DHCPv6 static reservations resolve to their expected addresses (special attention to the Protectli Vault host DUID entry).
- [ ] 6.3 Confirm dynamic DHCPv4 leases are issued within the configured pool range on each of the 5 interfaces.
- [ ] 6.4 Confirm dynamic DHCPv6 leases are issued within ::1000–::2000 on each of the 5 interfaces.
- [ ] 6.5 Confirm RA/SLAAC still functions via radvd on all 5 interfaces (no RA regression, no duplicate RA source).
- [ ] 6.6 Confirm Unbound DNS resolution is unaffected.
- [ ] 6.7 Confirm no IA_PD (Prefix Delegation) requests are being served (expected: none, dropped by design).

## 7. Burn-in and finalize

- [ ] 7.1 Monitor system logs for 1–2 weeks for port conflicts, repeated DHCP NAKs, or unexpected IPv6 connectivity reports (in case an undiscovered device depended on the dropped PD).
- [ ] 7.2 If a rollback is needed at any point during burn-in: re-enable ISC dhcpd/dhcpd6, disable dnsmasq, restore original ISC lease times; fall back to the step-1.1 config backup if a toggle-only rollback proves insufficient.
- [ ] 7.3 After a clean burn-in with no issues, uninstall ISC dhcpd + dhcpd6 to complete the deprecation.
