# dhcpv6-service Specification

## Purpose
TBD - created by archiving change dhcp-isc-to-dnsmasq-migration. Update Purpose after archive.
## Requirements
### Requirement: Stateful DHCPv6 leasing on all internal interfaces
dnsmasq SHALL provide stateful DHCPv6 leasing on LAN, 10_USER, 20_IOT, 30_GUEST, and 40_MNGT, replacing ISC dhcpd6. WAN and 50_VPN SHALL NOT run a DHCPv6 server.

#### Scenario: Client requests a stateful lease on any migrated interface
- **WHEN** a client without a static reservation sends a DHCPv6 request (Solicit/Request) on LAN, 10_USER, 20_IOT, 30_GUEST, or 40_MNGT
- **THEN** dnsmasq SHALL respond with an address from that interface's configured IA-NA range

#### Scenario: ISC dhcpd6 is fully disabled before dnsmasq starts
- **WHEN** dnsmasq DHCPv6 is enabled on any interface
- **THEN** ISC dhcpd6 SHALL already be disabled on that interface, so dnsmasq can bind the DHCPv6 port without conflict

### Requirement: DHCPv6 dynamic range preserved, Prefix Delegation dropped
Each interface's DHCPv6 dynamic range SHALL be ::1000–::2000 (matching the prior ISC dhcpd6 configuration) and SHALL use that same interface as its Constructor, so the partial range follows the current WAN-delegated prefix. Prefix Delegation SHALL NOT be configured on any interface, since no downstream router in the topology requests or consumes PD.

#### Scenario: Dynamic client receives an address in range
- **WHEN** a client with no static reservation requests a DHCPv6 lease on any migrated interface
- **THEN** dnsmasq SHALL issue an address within that interface's ::1000–::2000 range

#### Scenario: ISP delegated prefix changes
- **WHEN** an internal interface receives a different tracked prefix from WAN
- **THEN** its constructor-backed DHCPv6 range SHALL use the new prefix while retaining the ::1000–::2000 host range

#### Scenario: No PD offered
- **WHEN** any router sends a DHCPv6 Solicit with an IA_PD option on any migrated interface
- **THEN** dnsmasq SHALL NOT delegate a prefix, since PD is intentionally not configured

### Requirement: DHCPv6 static reservations preserved
The 2 existing DUID-keyed static DHCPv6 reservations on LAN SHALL be recreated in dnsmasq with stable partial addresses: "Protectli Vault host" (DUID 00:02:00:00:ab:11:1e:22:ab:45:60:71:f9:0f → ::15a5), "Wired connection to Raspberry Pi" (DUID 00:01:00:01:2b:e4:8e:09:dc:a6:32:0c:46:6f → ::1db1). LAN's constructor SHALL combine each suffix with LAN's current tracked prefix.

#### Scenario: Reserved device requests a lease post-cutover
- **WHEN** a device with one of the 2 reserved DUIDs requests a DHCPv6 lease on LAN
- **THEN** dnsmasq SHALL assign that DUID's documented suffix under LAN's current tracked prefix

#### Scenario: Admin host must not lose its DHCPv6 address
- **WHEN** the Protectli Vault host (DUID 00:02:00:00:ab:11:1e:22:ab:45:60:71:f9:0f) requests a DHCPv6 lease after cutover
- **THEN** it SHALL receive LAN's current prefix combined with ::15a5

#### Scenario: Raspberry Pi presents multiple IAIDs
- **WHEN** the Raspberry Pi DUID presents either of its observed IAIDs
- **THEN** the controlled pre-cutover test SHALL demonstrate deterministic behavior and the intended NIC SHALL receive ::1db1 before production cutover is approved

### Requirement: No other interfaces have static DHCPv6 reservations
Only LAN SHALL have static DHCPv6 reservations. 10_USER, 20_IOT, 30_GUEST, and 40_MNGT SHALL have dynamic-only DHCPv6 ranges with no reservations, matching the prior ISC dhcpd6 configuration.

#### Scenario: Non-LAN client always receives a dynamic address
- **WHEN** any client on 10_USER, 20_IOT, 30_GUEST, or 40_MNGT requests a DHCPv6 lease
- **THEN** it SHALL receive a dynamically assigned address from that interface's range, since no reservation exists for any device on these interfaces

### Requirement: Router Advertisement ownership stays with radvd
dnsmasq's Router Advertisement sending SHALL remain disabled on all 5 interfaces. radvd SHALL remain the sole source of Router Advertisements, unchanged, in "Assisted" mode (A-bit + M-bit) on all 5 interfaces.

#### Scenario: dnsmasq does not send RA
- **WHEN** dnsmasq DHCPv6 is enabled on any interface
- **THEN** dnsmasq's RA-sending option SHALL remain off, so radvd is the only RA source on that interface

#### Scenario: SLAAC and stateful addressing continue to coexist
- **WHEN** a client on any migrated interface processes radvd's Router Advertisement (A-bit and M-bit both set)
- **THEN** the client SHALL be able to both self-assign a SLAAC address and obtain a stateful lease from dnsmasq, exactly as it did previously with radvd and ISC dhcpd6

