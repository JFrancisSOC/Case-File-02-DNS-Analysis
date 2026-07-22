# Case File 02: DNS Analysis

## Case Overview

| Field | Details |
|---|---|
| Case ID | CF-02 |
| Investigation date | July 21, 2026 |
| Investigation type | Proactive DNS Performance Review |
| Analyst | Jamaal Francis |
| Alert source | No security alert — home-lab user report |
| Severity | Informational |
| Status | Closed |
| Affected host | `FrancisHP` |
| Affected IP | `192.168.1.155` |
| DNS server | `CR200A.mynetworksettings.com` (`192.168.1.1`) |
| Capture interface | Wi-Fi |
| Analysis tool | Wireshark 4.6.7 |
| Operating system | Windows 11 |
| Final disposition | Benign DNS activity |

## Case Summary

A user reported that websites were taking longer than normal to load. I performed a home-lab DNS investigation on `FrancisHP` to determine whether DNS resolution was contributing to the reported delay.

I captured fresh network traffic, generated a lookup for `youtube.com`, reviewed the related DNS queries and responses, and compared the response times for the A, AAAA, and HTTPS records. The DNS responses completed without errors in approximately 37–43 milliseconds. The evidence did not show slow, suspicious, or malicious DNS activity during the test.

## Investigation Objective

- Capture fresh DNS traffic from the Wi-Fi interface.
- Identify the computer and DNS server involved in the communication.
- Review the query and response for `youtube.com`.
- Identify the returned IPv4 and IPv6 addresses.
- Examine the A, AAAA, and HTTPS DNS record details.
- Compare DNS response times with TTL cache values.
- Check for errors, unusual domains, repeated requests, or unexpected results.
- Determine whether containment or escalation was required.

## Evidence Collected

| Evidence | Description |
|---|---|
| `01 Wireshark Wi-Fi Interface.png` | Active Wi-Fi capture interface |
| `02 DNS Capture Started.png` | Live packet capture before filtering |
| `03 DNS Traffic Filter.png` | DNS display filter and filtered packets |
| `04 YouTube DNS Lookup Results.png` | `nslookup youtube.com` results |
| `05 DNS Query Analysis.png` | YouTube A-record query details |
| `06 DNS Response Analysis.png` | YouTube A-record response details |
| `07 DNS Record Details.png` | YouTube AAAA-record response details |
| `08 HTTPS DNS Record Analysis.png` | YouTube HTTPS-record response details |
| `Case File 02 DNS Analysis.pcapng` | Saved Wireshark packet capture |

## Network Indicators

| Type | Value | Context |
|---|---|---|
| Hostname | `FrancisHP` | Investigated computer |
| Internal IPv4 address | `192.168.1.155` | Investigated computer |
| DNS server hostname | `CR200A.mynetworksettings.com` | Local DNS resolver |
| DNS server IPv4 address | `192.168.1.1` | Source of the DNS responses |
| Domain | `youtube.com` | Domain investigated |
| Returned IPv4 address | `142.251.211.238` | YouTube A record |
| Returned IPv6 address | `2607:f8b0:4008:80f::200e` | YouTube AAAA record |
| Port | UDP `53` | DNS query and response traffic |
| Protocols | DNS, UDP, IPv4, IPv6 | Protocols reviewed during the investigation |

## Investigation Timeline

| Step | Analyst action | Result |
|---|---|---|
| 1 | Reviewed the available capture interfaces | Identified Wi-Fi as the active interface |
| 2 | Started a live capture | Confirmed packets were moving across the interface |
| 3 | Applied the `dns` display filter | Isolated DNS traffic from the rest of the capture |
| 4 | Ran `nslookup youtube.com` | Received valid IPv4 and IPv6 results from `192.168.1.1` |
| 5 | Applied `dns.qry.name == "youtube.com"` | Isolated the YouTube DNS transactions |
| 6 | Examined the A-record query and response | Verified the IPv4 answer, TTL, status, and response time |
| 7 | Examined the AAAA-record response | Verified the IPv6 answer, TTL, status, and response time |
| 8 | Examined the HTTPS-record response | Verified an additional successful DNS response |
| 9 | Stopped and saved the packet capture | Preserved the investigation as a `.pcapng` file |
| 10 | Reviewed the evidence for suspicious indicators | Found no DNS errors or clear malicious indicators |

## Evidence and Analysis

### Evidence 01 — Wi-Fi Interface

I opened Wireshark and reviewed the available interfaces before starting the investigation. The Wi-Fi activity graph showed live traffic, so I selected Wi-Fi as the correct capture interface.

![01 Wireshark Wi-Fi Interface](01%20Wireshark%20Wi-Fi%20Interface.png)

### Evidence 02 — DNS Capture Started

I started a live capture on the Wi-Fi interface and confirmed that packets were moving across the screen. I began with the unfiltered traffic so I could verify that the interface was capturing normally.

![02 DNS Capture Started](02%20DNS%20Capture%20Started.png)

### Evidence 03 — DNS Traffic Filter

I entered the following Wireshark display filter to isolate DNS traffic:

```text
dns
```

The green filter bar confirmed that the filter was valid. Wireshark then displayed DNS packets without unrelated traffic filling the packet list.

![03 DNS Traffic Filter](03%20DNS%20Traffic%20Filter.png)

### Evidence 04 — YouTube DNS Lookup

I used Command Prompt to generate fresh DNS traffic:

```text
nslookup youtube.com
```

The lookup returned a non-authoritative answer from the local DNS server.

| Lookup field | Observed value |
|---|---|
| DNS server | `CR200A.mynetworksettings.com` |
| DNS server address | `192.168.1.1` |
| Requested domain | `youtube.com` |
| Returned IPv4 address | `142.251.211.238` |
| Returned IPv6 address | `2607:f8b0:4008:80f::200e` |
| Answer type | Non-authoritative answer |

My first attempt contained a typo: `nslookuo`. Command Prompt returned a not-recognized error. I corrected the command to `nslookup` and completed the lookup successfully.

![04 YouTube DNS Lookup Results](04%20YouTube%20DNS%20Lookup%20Results.png)

### Evidence 05 — DNS Query Analysis

I used the following display filter to isolate DNS traffic related to YouTube:

```text
dns.qry.name == "youtube.com"
```

I selected the A-record query and expanded the DNS query details. The query requested the IPv4 address associated with `youtube.com`. The query traveled from `FrancisHP` at `192.168.1.155` to the DNS server at `192.168.1.1` using destination port `53`.

![05 DNS Query Analysis](05%20DNS%20Query%20Analysis.png)

### Evidence 06 — A-Record Response Analysis

I selected the matching A-record response and expanded its answer details.

| A-record field | Observed value |
|---|---|
| Response packet | `1353` |
| Request packet | `1351` |
| Source | `192.168.1.1` |
| Destination | `192.168.1.155` |
| Source port | `53` |
| Destination port | `50896` |
| Transaction ID | `0x9ebe` |
| Record type | A |
| Class | IN |
| Returned IPv4 address | `142.251.211.238` |
| TTL | `250 seconds` — 4 minutes, 10 seconds |
| Response status | No error |
| Response time | `37.397300 milliseconds` |
| Answers returned | `1` |

The response came from the DNS server on source port `53` and returned to `FrancisHP`. The YouTube IP address was contained inside the DNS answer; YouTube was not the source of the DNS response.

![06 DNS Response Analysis](06%20DNS%20Response%20Analysis.png)

### Evidence 07 — AAAA-Record Response Analysis

I selected the AAAA-record response and expanded the answer details.

| AAAA-record field | Observed value |
|---|---|
| Response packet | `1354` |
| Request packet | `1350` |
| Transaction ID | `0x1a59` |
| Source port | `53` |
| Destination port | `54666` |
| Record type | AAAA (`28`) |
| Class | IN |
| Returned IPv6 address | `2607:f8b0:4008:80f::200e` |
| TTL | `73 seconds` — 1 minute, 13 seconds |
| Data length | `16 bytes` |
| Response status | No error |
| Response time | `37.198700 milliseconds` |

The AAAA record returned a valid IPv6 address. Its TTL was lower than the A-record TTL, so this cached answer would expire sooner. The TTL did not measure page-load speed; it showed how long the DNS answer could remain cached before a new lookup was needed.

![07 DNS Record Details](07%20DNS%20Record%20Details.png)

### Evidence 08 — HTTPS DNS Record Analysis

I reviewed an HTTPS DNS record for `youtube.com`. This was a separate DNS transaction from the A and AAAA records.

| HTTPS-record field | Observed value |
|---|---|
| Record type | HTTPS (`65`) |
| TTL | `289 seconds` |
| Response status | No error |
| Response time | `42.829100 milliseconds` |

This response also completed without an error. Its response time was under 43 milliseconds and did not show slow DNS resolution during the test.

![08 HTTPS DNS Record Analysis](08%20HTTPS%20DNS%20Record%20Analysis.png)

## Investigation Findings

1. `FrancisHP` used local IPv4 address `192.168.1.155`.
2. The local DNS resolver was `CR200A.mynetworksettings.com` at `192.168.1.1`.
3. DNS traffic used UDP port `53`.
4. The A record returned IPv4 address `142.251.211.238`.
5. The AAAA record returned IPv6 address `2607:f8b0:4008:80f::200e`.
6. The A, AAAA, and HTTPS responses returned with no errors.
7. The observed response times ranged from approximately 37 to 43 milliseconds.
8. The TTL values were `250 seconds` for the A record, `73 seconds` for the AAAA record, and `289 seconds` for the HTTPS record.
9. The response-time evidence did not support the report that DNS resolution was slow during this test.
10. I did not observe misspelled domains, unexpected returned addresses, repeated failed lookups, or other clear malicious indicators in the reviewed traffic.

## Analyst Assessment

The DNS activity appeared normal. The local DNS server returned valid A, AAAA, and HTTPS records for `youtube.com`, all reviewed responses showed a no-error status, and the response times remained below 43 milliseconds.

The TTL values were cache durations, not measures of network delay. Based on the traffic reviewed, DNS resolution did not appear to be the cause of the reported slow webpage loading during this test. A broader performance investigation would be needed if the user continued to experience slow browsing.

## Actions Taken

- Captured fresh DNS traffic from the active Wi-Fi interface.
- Generated a controlled DNS lookup for `youtube.com`.
- Isolated the domain traffic with Wireshark display filters.
- Compared the DNS query with the matching responses.
- Reviewed A, AAAA, and HTTPS record details.
- Recorded the returned addresses, TTL values, response statuses, and response times.
- Preserved the packet capture as `Case File 02 DNS Analysis.pcapng`.
- Documented the command typo and successful correction.
- No containment action was taken because no malicious activity was identified.
- No escalation was required.

## Final Disposition

| Closure field | Result |
|---|---|
| Final disposition | Benign |
| DNS performance finding | No slow DNS response observed during the test |
| Security finding | No clear malicious DNS activity identified |
| Containment | None |
| Escalation | Not required |
| Case status | Closed |

## Case Closure Notes

I closed the case as benign after reviewing the saved packet capture and eight supporting screenshots. The evidence showed successful DNS responses for `youtube.com` in approximately 37–43 milliseconds with no errors.

The test did not reproduce slow DNS resolution. If slow browsing continued, the next step would be to investigate other possible causes, such as Wi-Fi quality, browser performance, system resource usage, or the connection to the destination service.
