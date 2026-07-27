## Context

OPNsense currently runs ISC dhcpd (DHCPv4) and ISC dhcpd6 (DHCPv6) as the DHCP backend on 5 internal interfaces: LAN (192.168.1.0/24), 10_USER (192.168.10.0/24), 20_IOT (192.168.20.0/24), 30_GUEST (192.168.30.0/24), 40_MNGT (192.168.40.0/24). ISC dhcpd/dhcpd6 is deprecated upstream. WAN (DHCP/DHCPv6-PD client only, from the ISP) and 50_VPN (WireGuard, self-managed addressing) run no DHCP server and are out of scope.

Unbound (DNS resolver) and radvd (Router Advertisements, RA mode "Assisted" on all 5 interfaces) are both active today and are explicitly **not** part of this migration.

Live-data investigation (via read-only OPNsense API queries) established the actual current configuration, since OPNsense exposes no API to read ISC dhcpd/dhcpd6 settings directly (only lease tables and service start/stop) — pool ranges, options, and per-interface enablement were confirmed via lease-table inspection cross-checked with direct GUI confirmation from the operator, because lease presence alone is an unreliable signal (an enabled-but-idle pool with zero active leases is indistinguishable from a disabled one). This blind spot caused two scope corrections during discovery: DHCPv4 and DHCPv6 both turned out to be enabled on all 5 interfaces, not just the subset where active leases happened to exist.

**Current DHCPv4 configuration (all interfaces, confirmed by operator):**
| Interface | Pool range | Static reservations | Options |
|---|---|---|---|
| LAN | 192.168.1.10–192.168.1.200 | 9 (listed below) | none set |
| 10_USER | 192.168.10.10–192.168.10.200 | 0 | none set |
| 20_IOT | 192.168.20.10–192.168.20.200 | 0 | none set |
| 30_GUEST | 192.168.30.10–192.168.30.200 | 0 | none set |
| 40_MNGT | 192.168.40.100–192.168.40.200 | 0 | none set |

LAN's 9 static DHCPv4 reservations (MAC-keyed): u6-ap-meterkast 192.168.1.5 (60:22:32:e8:73:f7), u6-ap-overloop 192.168.1.6 (60:22:32:e8:5a:ef), u-ap-overkapping 192.168.1.7 (f4:e2:c6:16:95:7b), qnap 192.168.1.50 (00:08:9b:cc:6a:a3), canon-werkkamer 192.168.1.200 (f4:a9:97:d1:6a:a3), pi 192.168.1.201 (dc:a6:32:0c:46:6e), protectli 192.168.1.202 (00:e0:67:2f:f3:28) — **admin tools host, must survive cutover**, energymanager 192.168.1.203 (b8:d8:12:a1:d9:df), pi5 192.168.1.204 (88:a2:9e:07:25:e2).

**Current DHCPv6 configuration (all interfaces, confirmed by operator):**
| Interface | Range | Prefix Delegation | Static reservations |
|---|---|---|---|
| LAN | ::1000–::2000 | /48 (unused, no downstream router) | 2 (below) |
| 10_USER | ::1000–::2000 | /48 (unused) | 0 |
| 20_IOT | ::1000–::2000 | /48 (unused) | 0 |
| 30_GUEST | ::1000–::2000 | /48 (unused) | 0 |
| 40_MNGT | ::1000–::2000 | /48 (unused) | 0 |

LAN's 2 static DHCPv6 reservations (DUID-keyed): "Protectli Vault host" (00:02:00:00:ab:11:1e:22:ab:45:60:71:f9:0f) — same host as the DHCPv4 admin box, "Wired connection to Raspberry Pi" (00:01:00:01:2b:e4:8e:09:dc:a6:32:0c:46:6f).

## Goals / Non-Goals

**Goals:**
- Fully retire ISC dhcpd and ISC dhcpd6 as the DHCPv4/DHCPv6 backend on all 5 internal interfaces.
- Replace them with dnsmasq, recreating every pool range and every static reservation (9 DHCPv4 + 2 DHCPv6) exactly, so no client experiences an address/config change.
- Keep the resulting configuration as simple as possible: no features are enabled beyond what is used today.
- Preserve safe, fast rollback to ISC during a burn-in period.

**Non-Goals:**
- No change to Unbound (DNS resolver stays as-is, dnsmasq's own internal DNS/registration features are not used).
- No change to Router Advertisements — radvd keeps 100% ownership of RA on all 5 interfaces; dnsmasq's RA-sending stays disabled everywhere.
- No DHCPv6 Prefix Delegation — dropped entirely (see Decisions).
- No introduction of new DHCP features (HA/failover, DDNS, vendor-class scoping) even though dnsmasq/Kea both technically support some of these — none are used today and none are being requested by this change.
- No migration of WAN or 50_VPN — neither runs a DHCP server today.

## Decisions

**1. dnsmasq over Kea.** OPNsense's own documentation designates dnsmasq the default replacement for ISC dhcpd in small/medium deployments ("When in doubt, our advise is to use Dnsmasq"), reserving Kea for large-scale (1000+ lease) deployments. This network has ~40 DHCPv4 + 13 DHCPv6 leases total. Kea's theoretical advantages (HA peer sync, DDNS, client classing) are all unused today and would add operational complexity with no current benefit. OPNsense's Kea integration also does not support DNS registration ("DNS registration is also not possible" — Kea has this same limitation dnsmasq has, so it isn't a differentiator either way here). dnsmasq is simpler to operate and matches the existing config surface exactly.
  - *Alternative considered*: Kea, rejected — no current need for its differentiators, more complex setup for custom options, not the vendor-recommended default for this scale.

**2. Full scope: all 5 interfaces, both DHCPv4 and DHCPv6.** Initial analysis (based on lease-table presence) assumed a narrower scope (DHCPv4 on LAN+20_IOT only, DHCPv6 on LAN only). Operator confirmation revealed both services are actually enabled on all 5 interfaces. Migrating only a subset would leave the deprecated ISC daemons partially in place, defeating the purpose of the change. A combined single-pass migration (rather than phased per-interface) was chosen since the 3 additional interfaces (10_USER, 30_GUEST, 40_MNGT) have zero reservations and empty/idle dynamic pools — negligible incremental risk.
  - *Alternative considered*: phase LAN first, other interfaces later — rejected by operator as unnecessary given the low risk on the additional interfaces.

**3. Drop DHCPv6 Prefix Delegation.** ISC dhcpd6 has a /48 PD setting configured on every interface, but no downstream router anywhere in the topology requests or uses PD (confirmed with operator). Carrying PD forward into dnsmasq would add configuration complexity for a feature with zero current consumers. Dropping it keeps each interface's DHCPv6 config to a single IA-NA range, which is the simplest config that matches actual usage.
  - *Alternative considered*: replicate PD as-is for parity — rejected, contradicts the "keep it as simple as possible" goal and preserves an unused feature.

**4. radvd keeps 100% Router Advertisement ownership; dnsmasq's RA-sending stays off everywhere.** RA mode is "Assisted" (A-bit + M-bit) on all 5 interfaces today, provided by radvd. dnsmasq is capable of sending RA itself, but OPNsense's docs explicitly warn against running two RA servers on one system. Since RA is a shared concern across interfaces this migration does not need to touch, and since disabling radvd was never requested, the only zero-risk option is leaving radvd fully in charge and configuring dnsmasq purely for stateful DHCPv6 lease/reservation handling (which the existing "Assisted" M-bit already expects).
  - *Alternative considered*: let dnsmasq take over RA too — rejected, out of scope and unnecessary risk to interfaces not otherwise part of this change.

**5. ISC dhcpd/dhcpd6 disabled, not uninstalled, until burn-in completes.** Keeps rollback to a single service toggle during the initial post-cutover window, rather than requiring a package reinstall.

## Risks / Trade-offs

- [Risk] dnsmasq fails to bind DHCP ports if ISC dhcpd/dhcpd6 is not fully disabled first (OPNsense docs confirm this failure mode explicitly) → Mitigation: disable ISC dhcpd + dhcpd6 completely before enabling dnsmasq; verify service status before proceeding.
- [Risk] A static reservation is mistyped (MAC/DUID) during dnsmasq config entry, causing a device (especially the Protectli admin host) to lose its expected address → Mitigation: validation checklist checks all 9 DHCPv4 + 2 DHCPv6 static reservations by MAC/DUID immediately post-cutover, before declaring success.
- [Risk] A device other than the Protectli/Pi pair silently relies on the /48 PD currently configured, undetected because no downstream router is currently active → Mitigation: PD removal is reversible (re-add to dnsmasq or fall back to ISC) during burn-in; monitor for unexpected IPv6 connectivity complaints during the burn-in window.
- [Risk] Some other ISC-adjacent configuration not yet surfaced (e.g. a relay agent, a DHCP option on an interface not yet double-checked) exists but wasn't caught during discovery → Mitigation: operator to do a final visual pass over Services → ISC DHCPv4/DHCPv6 for all 5 interfaces immediately before starting the cutover tasks, cross-checking against the tables in this document.
- [Trade-off] Combined single-pass migration (all 5 interfaces at once) is faster but means a config mistake on a low-traffic interface (e.g. 40_MNGT) is discovered at the same time as on LAN, rather than being caught earlier on a lower-stakes interface first. Accepted by operator given the low complexity of the additional interfaces (no reservations, plain pools).

## Migration Plan

1. **Pre-cutover backup**: take a named OPNsense configuration backup as a single-click full-config revert point.
2. **Final visual confirmation** (operator): re-check Services → ISC DHCPv4/DHCPv6 for all 5 interfaces against the tables in Context above, to close the discovery blind spot noted in Risks.
3. **Configure dnsmasq fully while disabled**: DHCPv4 pools + 9 static reservations, DHCPv6 ranges (::1000–::2000, no PD) + 2 static reservations, on all 5 interfaces. dnsmasq stays disabled during this step; ISC keeps serving clients.
4. **Shorten ISC lease times** (DHCPv4 and DHCPv6, all interfaces) to a short window (e.g. 5–10 minutes) ahead of the cutover so any rollback window is short and so old leases expire quickly if rollback isn't needed.
5. **Cutover**: disable ISC dhcpd and ISC dhcpd6 (all interfaces) → enable dnsmasq DHCPv4 and DHCPv6 (all 5 interfaces, RA-sending left off) → confirm dnsmasq service starts cleanly (no port-bind errors in system log).
6. **Immediate validation** (see tasks.md for the full checklist): confirm all 9 DHCPv4 and 2 DHCPv6 static reservations resolve correctly, dynamic pools issue leases within range on all 5 interfaces, RA/SLAAC still functions via radvd, Unbound resolution unaffected.
7. **Burn-in period** (recommend 1–2 weeks): monitor logs for port conflicts or repeated NAKs; keep ISC dhcpd/dhcpd6 installed but disabled as an instant rollback path.
8. **Rollback path** (any point during burn-in): re-enable ISC dhcpd/dhcpd6, disable dnsmasq, restore original ISC lease times. Fall back to the step-1 config backup if a partial/toggle rollback proves insufficient.
9. **Finalize**: after a clean burn-in with no issues, remove/uninstall ISC dhcpd + dhcpd6 to complete the deprecation goal.

## Open Questions

- Whether any relay agent, DHCP failover config, or other ISC-adjacent setting exists beyond what was surfaced in discovery has not been exhaustively ruled out — covered by the "final visual confirmation" step in the Migration Plan rather than blocking this design.
- Whether the /48 PD setting is used by anything outside the currently-known topology (e.g. a device that's currently powered off) — accepted as a low-probability risk given operator confirmation, with rollback available if it surfaces during burn-in.
