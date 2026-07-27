# Migrate OPNsense DHCPv4 From ISC to dnsmasq

## Summary
Your firewall is currently running:
- `ISC DHCPv4` on `LAN` and `20_IOT`
- `ISC DHCPv6` and `radvd` as well
- `Unbound` as the active DNS resolver
- `dnsmasq` installed but disabled and effectively unconfigured

This plan migrates **DHCPv4 only** from ISC to dnsmasq, keeps **Unbound** as DNS, and uses a **staged cutover** with rollback. It does **not** change IPv6 behavior.

DHCPv6 note:
- DHCPv6 is the IPv6 equivalent of DHCP for handing out IPv6 addresses and options such as DNS servers.
- In your environment it is not theoretical: there are active DHCPv6 leases on `LAN` and `20_IOT`, and `radvd` is also running.
- That means you should **not** remove or redesign IPv6 as part of the IPv4 migration unless you explicitly want a separate IPv6 project.

## Implementation Changes
1. Inventory the current ISC DHCPv4 behavior before touching services.
- Capture, per interface, the active pool ranges, gateway/DNS/domain options, lease times, static mappings, and any custom DHCP options.
- Verify whether ISC is registering DHCP leases or static mappings into local DNS today, because that affects host lookup expectations after cutover.
- Build a migration table for `LAN` and `20_IOT`: ISC setting -> dnsmasq equivalent.

2. Prepare dnsmasq for DHCP-only operation while preserving current DNS design.
- Leave `Unbound` as the resolver for clients.
- Enable dnsmasq only for DHCP service on `LAN` and `20_IOT`; do not make it the primary DNS listener for clients.
- Configure dnsmasq to advertise the router/Unbound path exactly as clients receive today.
- Recreate all DHCPv4 pools and static reservations in dnsmasq.
- Recreate any non-default DHCP options that are currently in ISC.
- Keep dnsmasq off on all other interfaces unless the audit proves they are in scope.

3. Reduce cutover risk before the switch.
- Shorten ISC DHCPv4 lease times on the migrated interfaces ahead of the maintenance window so clients rotate faster after the cut.
- Prepare a rollback sheet with the exact reverse actions: stop dnsmasq DHCP, re-enable ISC DHCPv4, reapply/restart services, renew affected clients.
- Take an OPNsense configuration backup immediately before the change.

4. Execute the maintenance-window cutover.
- Disable ISC DHCPv4 on `LAN` and `20_IOT`.
- Enable dnsmasq DHCP on those same interfaces with the prepared reservations, ranges, and options.
- Reconfigure and start dnsmasq, then confirm the service is healthy before forcing any client renewals.
- Leave `dhcpd6`, `radvd`, and `Unbound` unchanged.

5. Validate client behavior after cutover.
- Confirm new IPv4 leases are being issued from dnsmasq on both `LAN` and `20_IOT`.
- Confirm reserved devices keep their intended IPv4 addresses.
- Confirm ordinary clients receive the expected router, DNS server, domain, and lease time.
- Confirm hostnames that matter operationally still resolve the way you expect; if they do not, add explicit static host entries or adjust registration settings rather than changing DNS architecture mid-cutover.

## Public Interfaces / Behavior
- Client-visible IPv4 addressing on `LAN` and `20_IOT` should remain unchanged.
- Client DNS path should remain unchanged: clients continue using the existing router/Unbound setup.
- IPv6 behavior remains unchanged: `dhcpd6` and `radvd` stay in place.
- No new VLANs or interfaces are added to DHCP scope during this migration.

## Test Plan
- Before cutover:
  - Export and review the current DHCPv4 configuration for `LAN` and `20_IOT`.
  - Verify the full list of static IPv4 mappings is present in the migration table.
  - Verify any devices with operational dependencies on fixed addresses are identified.

- During cutover:
  - Obtain a fresh lease from a test client on `LAN`.
  - Obtain a fresh lease from a test client on `20_IOT`.
  - Verify one reserved device on each migrated interface gets the correct address.
  - Verify the advertised DNS server and default gateway match pre-cutover behavior.

- After cutover:
  - Check dnsmasq lease tables for active new leases.
  - Confirm there are no duplicate IPv4 leases or address conflicts.
  - Confirm key devices still resolve by expected names if name-based access is used.
  - Confirm IPv6 clients still receive IPv6 connectivity exactly as before.

## Assumptions
- Scope is limited to **DHCPv4 migration** only.
- `Unbound` remains the production DNS resolver.
- `LAN` and `20_IOT` are the only interfaces currently using ISC DHCPv4 and therefore the only ones migrated.
- Any DHCPv4 features not exposed cleanly through the current MCP read methods will be audited in the OPNsense UI/config before execution and mapped one-for-one into dnsmasq.
- If current hostname registration behavior cannot be matched automatically, explicit dnsmasq host entries will be used for critical devices rather than broad DNS architecture changes.
