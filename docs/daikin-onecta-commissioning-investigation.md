# Daikin Onecta Commissioning Investigation

Date: 2026-08-06

## Executive Summary

Commissioning a Daikin Perfera through the Onecta Android application fails with a timeout during cloud registration. Onecta loses local HTTP communication with the adapter at `192.168.20.99` while trying to change it from home-only operation to cloud-enabled operation. No adapter cloud activity was observed before that failure.

The strongest observation is independent of Onecta. In one non-clean-state test, a MacBook on the same IoT WLAN successfully requested the adapter's `user_info` endpoint five times before later requests timed out. The phone and Daikin adapter were confirmed to be associated with the same access point during a later failed attempt. This substantially weakens client isolation, inter-AP forwarding, DHCP, DNS, firewall policy, and Internet connectivity as causes.

The evidence points to instability in the Daikin DX4 adapter's local HTTP or network service, or an interaction between that service and Onecta. Resource exhaustion and a firmware defect are plausible mechanisms, not demonstrated causes. A local service problem is more likely than a network configuration problem.

## Scope

This report covers only the Daikin commissioning failure. It does not generalize conclusions from the separate Wi-Fi interruption or NU.nl investigations.

Investigation was read-only:

- No OPNsense configuration was changed.
- No UniFi configuration was changed.
- No Daikin configuration was intentionally changed outside normal Onecta commissioning attempts initiated by the user.
- Sensitive controller credentials and tokens were not included in this report.

## Environment

| Component | Observed value |
| --- | --- |
| Indoor unit | Daikin Perfera |
| Wi-Fi adapter | Daikin DX4 / `wlan-dx4` |
| Adapter family | BRP069C4x |
| Adapter revision | `2_6_1` |
| Onecta application | Android application |
| Adapter IPv4 address | `192.168.20.99` |
| Adapter MAC address | `f0:3e:05:ba:62:4c` |
| WLAN | `wlan-gg-iot-24ghz` |
| Network | IoT VLAN, `192.168.20.0/24` |
| Router | OPNsense with dnsmasq DHCP and Unbound DNS |

The adapter received a valid dynamic DHCP lease and retained the same IPv4 address throughout the observed attempts.

## Reported Symptom

Onecta successfully guides the adapter from its temporary setup access point onto the home IoT WLAN. Commissioning then times out during the cloud-registration phase.

Two attempts were investigated:

- 2026-08-05 approximately 20:36-20:40 CEST, represented by `Commissioning-20260805-204009.zip`.
- 2026-08-06 approximately 07:44-07:47 CEST, observed against live router data.

A later retry failed while the Android phone and Daikin adapter were connected to the same UniFi access point.

## Evidence

### 1. Joining the home WLAN succeeds

The Onecta diagnostic archive records the following successful sequence:

1. Onecta selected the Perfera/DX4 access-point commissioning flow.
2. The application discovered the adapter over UDP at its temporary setup address, `192.168.127.1`.
3. Onecta wrote the home WLAN settings successfully.
4. The adapter rebooted and joined the IoT WLAN as `192.168.20.99`.
5. Onecta rediscovered the adapter over UDP on the IoT WLAN.
6. Region selection, firmware inspection, serial communication, and timezone configuration succeeded.

The Android phone initially rejoined a different regular SSID, causing `wrong_network` and `not_on_same_network` messages. The user corrected this, and Onecta subsequently rediscovered the adapter. That temporary error is not the final commissioning failure.

This sequence proves that SSID credentials, WPA association, DHCP address assignment, and at least some bidirectional local communication were functioning.

### 2. Failure occurs during local HTTP control

Before cloud registration, the adapter reported:

- `cloudConnected=false`
- `cloudConnectionDisabled=true`
- polling method `home_only`
- no adapter or serial error

At approximately 20:38:15 CEST, Onecta began its cloud-registration step. The requests involved were still local requests from the phone to the adapter, not adapter-to-cloud traffic:

```text
GET http://192.168.20.99/config/adapter/user_info
PUT http://192.168.20.99/config/adapter/user_info
```

Observed behavior:

1. The initial GET stalled.
2. A retry completed after approximately 33 seconds with HTTP 200 and `method=home_only`.
3. Onecta attempted a PUT to enable cloud polling at approximately 20:38:48.
4. Further attempts occurred at approximately 20:39:22 and 20:39:50.
5. Every PUT attempt timed out.
6. At approximately 20:40:09, Onecta reported `REGISTERING_TO_CLOUD_FAILED`.
7. The underlying application error was a local `HttpError NETWORK_ERROR` for the adapter URL shown above.

There is no evidence that the adapter reached the stage where it would perform cloud DNS lookups or establish a cloud connection. The logs instead show local control failing first.

### 3. Live router data does not show a DHCP or DNS failure

During the fresh 2026-08-06 attempt:

- OPNsense retained a valid lease for `192.168.20.99`.
- OPNsense ARP data showed the adapter present on the IoT network.
- Unbound query history covered 07:43:47-07:49:23 CEST.
- No DNS request originated from `192.168.20.99` during that interval.
- The phone successfully resolved `api.onecta.daikineurope.com` and `wsapi.onecta.daikineurope.com` immediately before commissioning.

Absence of adapter DNS traffic is consistent with the application log: local HTTP control failed before cloud operation was enabled. It is not evidence of a DNS failure.

Historical firewall logging did not retain the relevant interval and therefore cannot prove whether later cloud traffic would have been allowed. No adapter cloud connection was observed, and the local HTTP failure is sufficient to explain the reported Onecta error.

### 4. IoT Internet connectivity works

From a client on the IoT VLAN, the following worked:

- IPv4 Internet access
- IPv6 Internet access
- DNS resolution
- HTTPS access to Daikin's public website

This excludes a general IoT VLAN Internet outage. It does not exclude a device-specific firewall rule or a problem affecting only a particular cloud endpoint. Inter-VLAN access from trusted clients is intentionally restricted, which explains why the adapter is normally reachable only while the diagnostic client is on the same IoT WLAN.

### 5. Local adapter reachability is unstable

While a MacBook was on the IoT WLAN:

- The IoT gateway replied to 30 of 30 ICMP probes, averaging approximately 6.7 ms.
- The Daikin adapter replied to only 1 of 30 probes.
- TCP port 80 initially accepted a connection.
- Four subsequent HTTP connection attempts timed out.

ICMP alone is not decisive because embedded devices may suppress or deprioritize it. The HTTP failures are directly relevant because Onecta uses the same local HTTP service.

### 6. The failure reproduces without Onecta

A MacBook on the same IoT WLAN requested the exact endpoint used by Onecta. The test issued one request every two seconds, with a two-second connection timeout and a five-second total timeout:

```text
http://192.168.20.99/config/adapter/user_info
```

In this observed sequence, the first five requests succeeded and subsequent requests timed out. The number of failed requests was not recorded, and the adapter had not been returned to a documented clean-boot state before this test. Repetition from a clean state is still required to establish whether five requests is a consistent threshold.

This is the strongest finding because it reproduces the adapter's local service failure without the phone, Onecta, cloud services, DNS, or routing through OPNsense.

Browsing to `/config` itself reports that the resource does not exist. That response is expected and does not contradict the endpoint result: `/config` is not a browsable route, while `/config/adapter/user_info` is a specific API endpoint.

### 7. UniFi's excellent Wi-Fi score does not contradict the failure

UniFi reports an excellent Wi-Fi experience for the Daikin adapter. During a later failed attempt, the phone and adapter were also confirmed on the same access point.

The UniFi score primarily describes association quality and radio-level observations. It does not verify that the adapter's embedded HTTP server is responsive. A device may remain associated with strong signal and still have a stalled application service, exhausted TCP connection table, or hung network stack.

Same-AP placement removes inter-AP forwarding as a necessary condition for the failure. Successful local browser access also makes strict client isolation unlikely.

## Hypothesis Assessment

| Hypothesis | Assessment | Evidence |
| --- | --- | --- |
| Local HTTP communication becomes unavailable | High confidence | Exact local endpoint succeeds several times, then times out; matches Onecta logs. The failing component within that path is not proven. |
| Adapter firmware and Onecta request pattern interact badly | Plausible, unproven | Onecta retries local GET/PUT operations, but no successful control or request-pattern comparison is available. |
| Weak Wi-Fi signal | Low confidence | UniFi reports excellent experience; phone and adapter were on the same AP; gateway remained healthy. |
| UniFi client isolation | Low confidence | Phone and adapter exchanged UDP and HTTP; laptop can reach adapter; failure is intermittent rather than deterministic. |
| Cross-AP client forwarding | Excluded for latest attempt | Phone and adapter were confirmed on the same AP and the failure persisted. |
| DHCP lease loss or address reassignment | Excluded for observed attempts | Stable valid lease, same IPv4 address, successful onboarding and local communication. No address-conflict capture was performed. |
| Unbound DNS failure | Excluded for observed failure | Onecta failed against a literal local IP before adapter cloud DNS began. |
| IoT outbound firewall policy | Not needed to explain observed failure | Local HTTP failed first and general IoT outbound access works; device-specific policy was not directly tested. |
| Daikin cloud outage | Not needed to explain observed failure | Local PUT requests timed out and no adapter cloud activity was observed; direct-IP cloud access was not tested. |
| Phone-specific networking problem | Substantially weakened | Same endpoint also becomes unresponsive from a MacBook. |

## Conclusion

The available evidence does not support changing or rolling back DHCP, DNS, firewall, or UniFi configuration to resolve this incident.

The evidence points to the Daikin DX4 adapter's local service or its interaction with Onecta. In one observed sequence, the adapter's local API initially responded and later became unreachable after several requests. This behavior is consistent with the commissioning archive: Onecta successfully performs early local setup operations, then its later GET/PUT sequence encounters a stalled service and reports a cloud-registration timeout.

The precise internal failure remains unresolved. The adapter may be exhausting a small connection pool, leaking HTTP connections, rate-limiting unexpectedly, entering a power-management fault, or hanging part of its network service. Determining which mechanism applies requires adapter-side diagnostics or vendor knowledge unavailable through the network.

## Recommended Next Steps

### 1. Characterize the stalled state

When HTTP requests begin timing out, run only these limited probes from a client on the IoT WLAN:

```bash
ping -c 10 192.168.20.99
nc -vz -G 3 192.168.20.99 80
```

Interpretation:

- ICMP succeeds but TCP port 80 fails: suggests TCP service, connection handling, filtering, or rate limiting rather than complete loss of association.
- ICMP and TCP both fail while the gateway remains reachable: suggests an adapter radio or broader network-stack problem, subject to the adapter's ICMP behavior.
- TCP connects but HTTP requests fail: suggests the HTTP service or endpoint is stalled while basic TCP remains available.

Avoid continuous probing during commissioning because the adapter appears sensitive to repeated connections.

### 2. Measure recovery

After reproducing the timeout, stop all requests and test one request after increasing quiet intervals, for example one, five, and fifteen minutes. Record whether service returns without power cycling. Recovery after a fixed delay would support connection-slot exhaustion or rate limiting; recovery only after a reboot would support a persistent firmware hang.

### 3. Retry from a clean adapter state

Human-operated sequence:

1. Stop browser, curl, and other local polling.
2. Power-cycle the Daikin adapter or indoor unit according to Daikin's documented procedure.
3. Allow it to reconnect fully.
4. Confirm Onecta is current.
5. Run one commissioning attempt without parallel diagnostics.
6. Record exact start and failure timestamps.

### 4. Check firmware and vendor support

Ask Daikin support whether adapter revision `2_6_1` has known local API, connection exhaustion, or Onecta commissioning defects for BRP069C4x/DX4 adapters. Provide:

- This report
- The original Onecta commissioning archive
- Exact timestamps
- The observed sequence in which five requests succeeded before subsequent requests timed out
- Confirmation that the phone and adapter were on the same AP
- Confirmation that DHCP assignment and local discovery succeeded

### 5. Avoid unrelated network changes

Do not simultaneously change DHCP, DNS, firewall, access-point channels, client isolation, fast roaming, or VLAN policy. Those changes would destroy causal evidence and are not supported by current findings.

## Remaining Unknowns

- Whether port 80 still accepts TCP connections after the HTTP endpoint stalls.
- Whether the adapter recovers after a predictable quiet period.
- Whether a power cycle always restores the endpoint.
- Whether the failure occurs after exactly five connections from a clean boot.
- Whether HTTP/1.0 with explicit `Connection: close` changes the threshold.
- Whether a newer adapter firmware exists.
- Whether Daikin recognizes this as a known Onecta or DX4 defect.

## Confidence Statement

Confidence is high that DHCP lease loss, DNS resolution, or a general IoT Internet outage is not required to explain the observed commissioning failure. Cloud reachability and device-specific firewall policy were not directly tested. Confidence is high that local HTTP communication with the adapter fails. Confidence is moderate that the root defect is inside the adapter's local service or network stack; connection or resource exhaustion is one plausible mechanism, not yet a demonstrated cause. Adapter-side diagnostics are required to distinguish it from another local service hang.
