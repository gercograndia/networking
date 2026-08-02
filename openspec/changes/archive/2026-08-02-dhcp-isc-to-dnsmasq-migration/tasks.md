## 1. Pre-flight and rollback inventory

- [x] 1.1 Take a named OPNsense configuration backup before making any appliance changes, and verify that it appears in the backup list.
- [x] 1.2 Record the original ISC DHCPv4 and DHCPv6 default/maximum lease times for all 5 interfaces so rollback values are explicit. --> Default (7200 secs)
- [x] 1.3 Re-check Services → ISC DHCPv4 on LAN, 10_USER, 20_IOT, 30_GUEST, and 40_MNGT against design.md, including pools, reservations, options, failover, and custom configuration.
- [x] 1.4 Re-check Services → ISC DHCPv6 on all 5 interfaces against design.md, including ranges, PD, reservations, options, and custom configuration.
- [x] 1.5 Confirm DHCP relay configuration is empty and record the exact ISC package/plugin name that owns dhcpd and dhcpd6. -->  no relays, no destinations, plugin name: os-isc-dhcp version 1.0_6
- [x] 1.6 Record baseline service state: dhcpd running, dhcpd6 running, dnsmasq disabled, radvd running, and Unbound running on port 53.
- [x] 1.7 Prepare a VLAN-capable test client for all 5 interfaces and bring 40_MNGT link up; do not schedule cutover until DHCPv4 and DHCPv6 can be exercised on every interface.
- [x] 1.8 Confirm out-of-band or local-console recovery is available before testing the protectli administrative host.
- [x] 1.9 Resolve the Raspberry Pi shared-DUID/multi-IAID behavior in a controlled dnsmasq test; record the intended NIC/IAID and prove it receives ::1db1 deterministically. Treat failure as a cutover blocker.

## 2. Configure dnsmasq DHCPv4 while globally disabled

- [x] 2.1 Leave dnsmasq's global Enable toggle OFF while staging all configuration; ISC remains uninterrupted.
- [x] 2.2 Set dnsmasq DNS Listen Port to `0` so its DNS function is disabled and Unbound retains port 53.
- [x] 2.3 Select only LAN, 10_USER, 20_IOT, 30_GUEST, and 40_MNGT as dnsmasq service interfaces; leave WAN and 50_VPN unselected.
- [x] 2.4 Keep DHCP register firewall rules enabled and keep dnsmasq Router Advertisements disabled.
- [x] 2.5 Enable DHCP authoritative mode for the post-cutover state, when dnsmasq will be the sole DHCP server.
- [x] 2.6 Configure DHCPv4 ranges: LAN 192.168.1.10–192.168.1.200; 10_USER 192.168.10.10–192.168.10.200; 20_IOT 192.168.20.10–192.168.20.200; 30_GUEST 192.168.30.10–192.168.30.200; 40_MNGT 192.168.40.100–192.168.40.200.
- [x] 2.7 Add the 9 LAN reservations: u6-ap-meterkast 60:22:32:e8:73:f7 → 192.168.1.5; u6-ap-overloop 60:22:32:e8:5a:ef → 192.168.1.6; u-ap-overkapping f4:e2:c6:16:95:7b → 192.168.1.7; qnap 00:08:9b:cc:6a:a3 → 192.168.1.50; canon-werkkamer f4:a9:97:d1:6a:a3 → 192.168.1.200; pi dc:a6:32:0c:46:6e → 192.168.1.201; protectli 00:e0:67:2f:f3:28 → 192.168.1.202; energymanager b8:d8:12:a1:d9:df → 192.168.1.203; pi5 88:a2:9e:07:25:e2 → 192.168.1.204.
- [x] 2.8 Confirm no manual DHCPv4 DNS, gateway, domain, or NTP options exist; retain only OPNsense interface-derived defaults.

## 3. Configure dnsmasq DHCPv6 while globally disabled

- [x] 3.1 Configure LAN range ::1000–::2000 with Constructor LAN and no Prefix Delegation.
- [x] 3.2 Configure 10_USER range ::1000–::2000 with Constructor 10_USER and no Prefix Delegation.
- [x] 3.3 Configure 20_IOT range ::1000–::2000 with Constructor 20_IOT and no Prefix Delegation.
- [x] 3.4 Configure 30_GUEST range ::1000–::2000 with Constructor 30_GUEST and no Prefix Delegation.
- [x] 3.5 Configure 40_MNGT range ::1000–::2000 with Constructor 40_MNGT and no Prefix Delegation.
- [x] 3.6 Add LAN reservation "Protectli Vault host": client identifier 00:02:00:00:ab:11:1e:22:ab:45:60:71:f9:0f, partial address ::15a5.
- [x] 3.7 Add LAN reservation "Wired connection to Raspberry Pi": client identifier 00:01:00:01:2b:e4:8e:09:dc:a6:32:0c:46:6f, partial address ::1db1, using the IAID/NIC behavior proven in task 1.9.
- [x] 3.8 Confirm dnsmasq Router Advertisements remains globally OFF and no per-range setting can activate a second RA source.
- [x] 3.9 Confirm no manual DHCPv6 options are configured beyond OPNsense defaults.

## 4. Cutover preparation

- [x] 4.1 Review the rollback order: stop dnsmasq first, verify it stopped, start ISC, verify dhcpd and dhcpd6 run, then restore the lease times recorded in task 1.2.
- [x] 4.2 Set ISC DHCPv4 default/maximum lease times on all 5 interfaces to a recorded 5–10 minute window.
- [x] 4.3 Set ISC DHCPv6 default/maximum lease times on all 5 interfaces to the same recorded short window.
- [x] 4.4 Confirm every relevant active lease has renewed with the temporary duration, or wait until the latest lease issued under the original settings has expired.
- [x] 4.5 Reconfirm backup availability, local-console recovery, test-client readiness, and all task 1 blockers closed; make an explicit go/no-go decision.

## 5. Cutover

- [x] 5.1 Disable ISC DHCPv4 on all 5 interfaces.
- [x] 5.2 Disable ISC DHCPv6 on all 5 interfaces.
- [x] 5.3 Verify both dhcpd and dhcpd6 report stopped before enabling dnsmasq. Do not continue if either still runs.
- [x] 5.4 Enable dnsmasq and apply the staged configuration.
- [x] 5.5 Confirm dnsmasq reports running with no DHCP bind, constructor, reservation, or configuration errors in its log.
- [x] 5.6 Confirm Unbound remains running on port 53 and dnsmasq has no TCP/UDP port-53 listener.
- [x] 5.7 Confirm automatic DHCP firewall rules exist for exactly the 5 selected internal interfaces.

## 6. Immediate validation

- [x] 6.1 Force renewals or capture DHCP ACKs proving all 9 LAN DHCPv4 reservations receive their expected addresses; verify protectli → 192.168.1.202 before relying on remote administration.
- [x] 6.2 Force renewals or capture DHCPv6 Replies proving Protectli receives LAN-prefix + ::15a5 and the intended Raspberry Pi NIC receives LAN-prefix + ::1db1.
- [x] 6.3 Using the prepared test client, acquire a dynamic DHCPv4 lease inside the configured range on each of the 5 interfaces.
- [x] 6.4 Using the prepared test client, acquire a dynamic DHCPv6 lease inside constructor-derived ::1000–::2000 on each of the 5 interfaces.
- [x] 6.5 Verify WAN and 50_VPN receive no dnsmasq DHCP offer and have no generated DHCP allow rules.
- [x] 6.6 Capture or inspect RAs on all 5 interfaces: radvd is the sole source and Assisted behavior still provides managed DHCPv6 plus SLAAC.
- [x] 6.7 Confirm client IPv4 and IPv6 DNS resolution through Unbound on all 5 interfaces.
- [x] 6.8 Send or observe an IA_PD request and confirm dnsmasq delegates no prefix.
- [x] 6.9 Re-check dnsmasq, radvd, and Unbound logs and service state before declaring cutover successful.

## 7. Burn-in and finalize

- [ ] 7.1 Monitor logs and client reports for 1–2 weeks for bind errors, repeated DHCP NAKs, reservation failures, unexpected RA behavior, DNS failures, or IPv6 connectivity reports.
- [ ] 7.2 After clean burn-in, remove the exact ISC package/plugin recorded in task 1.5; do not remove an inferred package name.
- [ ] 7.3 Confirm dnsmasq, radvd, and Unbound still run after package removal, then repeat tasks 6.3–6.9.

Rollback contingency during cutover or burn-in: disable dnsmasq and verify it is stopped; re-enable ISC DHCPv4/DHCPv6 and verify dhcpd/dhcpd6 run; restore the lease times recorded in task 1.2. Restore the task-1.1 configuration backup if service-toggle rollback is insufficient.
