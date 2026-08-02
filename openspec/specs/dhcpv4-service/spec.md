# dhcpv4-service Specification

## Purpose
TBD - created by archiving change dhcp-isc-to-dnsmasq-migration. Update Purpose after archive.
## Requirements
### Requirement: DHCPv4 leasing on all internal interfaces
dnsmasq SHALL provide DHCPv4 leasing on LAN, 10_USER, 20_IOT, 30_GUEST, and 40_MNGT, replacing ISC dhcpd. WAN and 50_VPN SHALL NOT run a DHCPv4 server.

#### Scenario: Client requests a lease on any migrated interface
- **WHEN** a client without a static reservation sends a DHCPv4 request on LAN, 10_USER, 20_IOT, 30_GUEST, or 40_MNGT
- **THEN** dnsmasq SHALL respond with an address from that interface's configured dynamic pool range

#### Scenario: ISC dhcpd is fully disabled before dnsmasq starts
- **WHEN** dnsmasq DHCPv4 is enabled on any interface
- **THEN** ISC dhcpd SHALL already be disabled on that interface, so dnsmasq can bind the DHCP port without conflict

### Requirement: DHCPv4 dynamic pool ranges preserved
Each interface's DHCPv4 dynamic pool range SHALL match the range previously served by ISC dhcpd:
- LAN: 192.168.1.10–192.168.1.200
- 10_USER: 192.168.10.10–192.168.10.200
- 20_IOT: 192.168.20.10–192.168.20.200
- 30_GUEST: 192.168.30.10–192.168.30.200
- 40_MNGT: 192.168.40.100–192.168.40.200

#### Scenario: New dynamic client on an interface with no reservations
- **WHEN** a client with no static reservation requests a DHCPv4 lease on 10_USER, 30_GUEST, or 40_MNGT
- **THEN** dnsmasq SHALL issue an address within that interface's configured range and no other

### Requirement: DHCPv4 static reservations preserved
The 9 existing MAC-keyed static DHCPv4 reservations on LAN SHALL be recreated in dnsmasq with identical MAC-to-IP mappings: u6-ap-meterkast (60:22:32:e8:73:f7 → 192.168.1.5), u6-ap-overloop (60:22:32:e8:5a:ef → 192.168.1.6), u-ap-overkapping (f4:e2:c6:16:95:7b → 192.168.1.7), qnap (00:08:9b:cc:6a:a3 → 192.168.1.50), canon-werkkamer (f4:a9:97:d1:6a:a3 → 192.168.1.200), pi (dc:a6:32:0c:46:6e → 192.168.1.201), protectli (00:e0:67:2f:f3:28 → 192.168.1.202), energymanager (b8:d8:12:a1:d9:df → 192.168.1.203), pi5 (88:a2:9e:07:25:e2 → 192.168.1.204).

#### Scenario: Reserved device requests a lease post-cutover
- **WHEN** a device with one of the 9 reserved MAC addresses requests a DHCPv4 lease on LAN
- **THEN** dnsmasq SHALL assign the exact IP address previously assigned by ISC dhcpd for that MAC

#### Scenario: Admin host must not lose its address
- **WHEN** the protectli host (00:e0:67:2f:f3:28) requests a DHCPv4 lease after cutover
- **THEN** it SHALL receive 192.168.1.202, since this host is relied on for administrative access

### Requirement: No custom DHCPv4 options beyond defaults
No interface SHALL have custom DNS, gateway, domain, or NTP DHCP options configured, matching the "all others unset" state of the prior ISC dhcpd configuration.

#### Scenario: Client receives default options only
- **WHEN** any client requests a DHCPv4 lease on any migrated interface
- **THEN** dnsmasq SHALL supply only OPNsense's interface-derived defaults, including gateway, subnet mask, DNS server, domain name, and lease time, with no manually configured DHCP options

### Requirement: dnsmasq is DHCP-only and explicitly scoped
dnsmasq SHALL have its DNS Listen Port set to `0`. It SHALL select LAN, 10_USER, 20_IOT, 30_GUEST, and 40_MNGT as service interfaces with automatic DHCP firewall-rule registration enabled. WAN and 50_VPN SHALL NOT be selected and SHALL have no DHCP ranges.

#### Scenario: dnsmasq starts without disrupting Unbound
- **WHEN** dnsmasq is enabled after ISC dhcpd and dhcpd6 have stopped
- **THEN** dnsmasq SHALL bind the DHCP ports, SHALL NOT listen on TCP/UDP port 53, and Unbound SHALL remain the running DNS resolver on port 53

#### Scenario: Client requests DHCP on an excluded interface
- **WHEN** a DHCPv4 request arrives on WAN or 50_VPN
- **THEN** dnsmasq SHALL NOT offer a lease because that interface is neither selected nor assigned a range

