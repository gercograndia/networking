# IPv6 Connectivity Incident

Date: 2026-08-15

## Executive Summary

Some Android applications, including BNR on the Samsung S23 at `192.168.1.121`, hung or opened very slowly. The initial symptoms were reported around 11:30-11:32 CEST.

The fault is intermittent, end-to-end IPv6 connectivity failure upstream of OPNsense. IPv4, local DNS, LAN firewall policy, and Wi-Fi association were working. OPNsense allowed outbound IPv6 TCP connections, but external hosts never returned a TCP SYN-ACK. A Ziggo modem reboot restored IPv6 only briefly before the failure returned. This points to Ziggo IPv6 prefix-delegation routing, return-path, or CMTS provisioning rather than a local application or router configuration fault.

## Scope

This investigation was read-only:

- No OPNsense configuration was changed.
- No UniFi configuration was changed.
- No DNS blocklist entries were changed.

## Affected Environment

| Component | Observed value |
| --- | --- |
| Router | OPNsense |
| ISP | Ziggo |
| WAN IPv6 delegation | `2001:1c03:3817:4c00::/56` |
| LAN IPv6 prefix | `2001:1c03:3817:4c00::/64` |
| WAN IPv6 gateway | `fe80::201:5cff:fea0:d046%igc0` |
| S23 | `192.168.1.121`, MAC `9a:1e:80:7b:6a:84` |
| MacBook test client | `192.168.1.191` |

At the time of the investigation, the WAN link was up at 2.5 Gbps with no reported interface errors. OPNsense reported `WAN_DHCP6` as online. That only confirms reachability of the local gateway; it does not prove that external IPv6 traffic can return.

## Evidence

### DNS was working

During a controlled BNR launch, the S23 successfully resolved both A and AAAA records for its required services:

- `api.fdmg.org`
- `cdn.privacy-mgmt.com`
- `graph.facebook.com`
- `android.apis.google.com`

DNS resolution took at most 95 ms. The only blocked names were advertising or measurement services:

- `googleads.g.doubleclick.net`
- `census-app.scorecardresearch.com`

Those blocks do not include the BNR backend or consent CDN. They are not supported as the cause of the hang.

### IPv4 worked

The S23 established normal, bidirectional IPv4 HTTPS connections to Google, Amazon, and Cloudflare destinations during the BNR launch. Direct IPv4 access from the MacBook to `https://cdn.privacy-mgmt.com` also completed successfully.

### IPv6 TCP failed after leaving OPNsense

During the same S23 launch, OPNsense recorded 12 outbound IPv6 TCP/443 flows. Every flow was allowed by the normal LAN IPv6 rule, but remained in `SYN_SENT` with outbound traffic only and zero return packets.

Failed destinations included external Google, Cloudflare, Meta, and AWS addresses. The S23's failed AWS destinations matched the AAAA records for `cdn.privacy-mgmt.com`, a BNR startup dependency.

Direct tests from the MacBook reproduced the failure without the phone or BNR application:

```bash
curl --noproxy '*' -6 --connect-timeout 5 --max-time 8 https://www.google.com
curl --noproxy '*' -6 --connect-timeout 5 --max-time 8 https://cdn.privacy-mgmt.com
```

Both timed out at approximately five seconds. The equivalent IPv4 test succeeded. `--noproxy '*'` is required so the result represents direct LAN IPv6 connectivity rather than a configured proxy.

### Modem reboot was only temporary

Power-cycling the Ziggo modem briefly restored IPv6. The direct MacBook IPv6 test later timed out again while OPNsense still had the same delegated prefix, default route, clean WAN link, and online gateway.

This recovery-and-relapse pattern is consistent with an upstream Ziggo issue, not a persistent OPNsense firewall, DNS, Wi-Fi, or device configuration issue.

## Conclusion

The evidence supports an intermittent Ziggo IPv6 prefix-delegation return-path or CMTS provisioning fault.

Android prefers IPv6 when AAAA records are available. Applications can therefore appear hung while IPv6 connection attempts time out before they fall back to IPv4. BNR was affected because its `cdn.privacy-mgmt.com` dependency has AAAA records that resolve to the same AWS IPv6 range observed failing from the S23.

Do not change Unbound blocklists, LAN firewall rules, VLAN policy, or Wi-Fi roaming settings for this incident. Those components were not the observed failure point.

## Immediate Temporary Mitigation

Disable IPv6 router advertisements on the regular LAN so clients use IPv4 until Ziggo resolves the fault. This is a human-operated OPNsense configuration change.

1. Open `Services -> Router Advertisements` in OPNsense.
2. Find the enabled `LAN` entry only.
3. Do not change `10_USER`, `20_IOT`, `30_GUEST`, or `40_MNGT`.
4. Edit `LAN`, clear `Enabled`, then select `Save` and `Apply`.
5. Toggle Wi-Fi off and on for affected clients, including the S23 and MacBook.
6. Reopen BNR and other affected applications.

Expected result: LAN clients no longer receive IPv6 router advertisements and use working IPv4. Existing IPv6 addresses can persist briefly, so reconnecting clients is required.

Do not disable dnsmasq for this workaround. It is not the active router-advertisement service on this network.

Avoid `Interfaces -> Overview -> WAN -> Reload` unless a full WAN interruption is acceptable. It renews both IPv4 and IPv6 WAN connectivity and is not a targeted DHCPv6 renewal action.

## Ziggo Escalation

Send the following report to Ziggo support:

```text
IPv6 behind my modem fails intermittently while IPv4 continues to work.
A modem reboot briefly restores IPv6, then all external IPv6 HTTPS connections time out again.

OPNsense receives delegated prefix 2001:1c03:3817:4c00::/56 and has default gateway fe80::201:5cff:fea0:d046.
Outbound IPv6 TCP SYN packets leave OPNsense, but no replies return from Google, Cloudflare, AWS, or Meta destinations.

Please investigate DHCPv6 prefix-delegation routing, IPv6 return-path routing, and CMTS IPv6 provisioning for this connection.
```

Provide the incident date and any current failure timestamps. Ask Ziggo to confirm their investigation covers the delegated prefix's upstream route, not only the modem's WAN gateway reachability.

## Verification After Ziggo Fixes IPv6

Keep LAN router advertisements disabled until direct IPv6 tests pass consistently.

1. On a LAN MacBook, run these direct tests several times over at least 10 minutes:

```bash
curl --noproxy '*' -6 --connect-timeout 5 --max-time 8 https://www.google.com
curl --noproxy '*' -6 --connect-timeout 5 --max-time 8 https://cdn.privacy-mgmt.com
```

2. Each test must connect successfully. An HTTP response such as `403` from the CDN still proves IPv6 transport works; it is not an error for this check.
3. Re-enable the same `LAN` entry under `Services -> Router Advertisements`, then `Save` and `Apply`.
4. Reconnect the S23 and MacBook to Wi-Fi so they receive current IPv6 configuration.
5. Re-run the direct IPv6 tests from the MacBook.
6. Force-stop and reopen BNR on the S23. Confirm it loads normally over Wi-Fi.
7. Monitor affected applications for at least one day before treating the issue as resolved.

If direct IPv6 tests fail again, disable the LAN router advertisements again and update Ziggo with the new timestamps and the repeated modem-reboot relapse pattern.

## Remaining Unknowns

- The precise Ziggo component causing the IPv6 return-path failure.
- Whether the fault is tied to a specific delegated prefix lease, CMTS state, or broader regional issue.
- Why a modem reboot temporarily restores traffic before it fails again.

These require Ziggo-side diagnostics. Local evidence is sufficient to avoid unrelated network configuration changes while the provider investigates.
