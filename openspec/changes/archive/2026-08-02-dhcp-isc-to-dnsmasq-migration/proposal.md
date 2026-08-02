## Why

ISC dhcpd/dhcpd6 is deprecated upstream and no longer OPNsense's recommended path. It is currently running as the DHCPv4 and DHCPv6 server on every internal interface (LAN, 10_USER, 20_IOT, 30_GUEST, 40_MNGT). OPNsense's own documentation recommends dnsmasq as the default replacement for small/medium deployments like this one (Kea is positioned for large/enterprise-scale lease volumes this network doesn't have). Migrating now removes the deprecated dependency before it becomes unsupported, using the simplest tool that matches current usage exactly.

## What Changes

- Replace ISC dhcpd (DHCPv4) with dnsmasq DHCPv4 on all 5 internal interfaces: LAN, 10_USER, 20_IOT, 30_GUEST, 40_MNGT.
- Replace ISC dhcpd6 (DHCPv6) with dnsmasq DHCPv6 on the same 5 interfaces.
- Recreate all existing DHCPv4 pool ranges and the 9 LAN static reservations (MAC-keyed) 1:1 in dnsmasq.
- Recreate DHCPv6 dynamic ranges (::1000–::2000 per interface) with per-interface constructors so they follow the WAN-delegated prefix, and recreate the 2 LAN static reservations using their DUIDs and stable suffixes (::15a5 and ::1db1).
- **Drop DHCPv6 Prefix Delegation** (previously configured at /48 on every interface in ISC dhcpd6) — confirmed no downstream router requests PD on any interface; dropping it keeps the dnsmasq config to simple IA-NA ranges only, matching actual usage.
- Router Advertisements remain fully owned by radvd, unchanged, on all 5 interfaces — dnsmasq's own RA-sending stays disabled everywhere to avoid running two RA sources on one system.
- Unbound remains the unchanged DNS resolver; dnsmasq is DHCP-only. Its DNS Listen Port is explicitly set to `0` before startup so it cannot contend with Unbound on TCP/UDP port 53.
- Select only LAN, 10_USER, 20_IOT, 30_GUEST, and 40_MNGT as dnsmasq service interfaces and retain automatic DHCP firewall-rule registration. WAN and 50_VPN remain excluded.
- ISC dhcpd/dhcpd6 are disabled (not uninstalled) after cutover and validation, with a burn-in period before final removal.
- **BREAKING**: Any tooling, scripts, or documentation that assumes ISC dhcpd/dhcpd6 as the DHCP backend must be updated to reflect dnsmasq.

## Capabilities

### New Capabilities
- `dhcpv4-service`: dnsmasq provides DHCPv4 leasing (dynamic pools + static reservations) on LAN, 10_USER, 20_IOT, 30_GUEST, and 40_MNGT, replacing ISC dhcpd.
- `dhcpv6-service`: dnsmasq provides stateful DHCPv6 leasing (dynamic IA-NA ranges + static reservations) on the same 5 interfaces, replacing ISC dhcpd6, without taking on Router Advertisement duties.

### Modified Capabilities
- None — no existing specs are tracked for the current ISC dhcpd/dhcpd6 configuration.

## Impact

- **Affected systems**: OPNsense firewall/router (single instance, no HA peer) — services ISC DHCPv4 (`dhcpd`), ISC DHCPv6 (`dhcpd6`), dnsmasq (`os-dnsmasq`).
- **Affected interfaces**: LAN (192.168.1.0/24), 10_USER (192.168.10.0/24), 20_IOT (192.168.20.0/24), 30_GUEST (192.168.30.0/24), 40_MNGT (192.168.40.0/24). WAN and 50_VPN (WireGuard) are out of scope — neither runs a DHCPv4/v6 server today.
- **Affected clients**: ~40 DHCPv4 leases (9 static on LAN, rest dynamic across LAN/20_IOT) and 13 DHCPv6 leases (2 static on LAN, rest dynamic), plus all dynamic-pool clients on 10_USER/30_GUEST/40_MNGT (currently empty pools with no active leases).
- **Not affected**: Unbound (DNS resolver), radvd (Router Advertisements), WAN's own DHCPv6-PD client from the ISP.
- **Rollback surface**: ISC dhcpd/dhcpd6 stay installed and can be re-enabled as a straight service toggle during the burn-in period; a full OPNsense config backup is taken before any change as a secondary revert path.
- **Validation requirement**: a VLAN-capable test client and an active 40_MNGT link are required to prove DHCPv4, DHCPv6, RA, and DNS behavior on every migrated interface; lease-table configuration rows alone are not accepted as proof.
