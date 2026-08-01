# Case File 02: DNS Analysis

## Case Overview

| Case Detail | Information |
|---|---|
| Case ID | CF-02 |
| Investigation Date | July 21, 2026 |
| Investigation Type | DNS performance and security review |
| Analyst | Jamaal Francis |
| Alert Source | User report — home-lab investigation |
| Severity | Informational |
| Status | Closed |
| Affected Host | `FrancisHP` |
| Affected IP Address | `192.168.1.155` |
| DNS Server | `CR200A.mynetworksettings.com` (`192.168.1.1`) |
| Capture Interface | Wi-Fi |
| Tools | Wireshark 4.6.7 and Command Prompt |
| Operating System | Windows 11 |
| Final Disposition | Benign DNS activity |

## Case Summary

A user reported that websites were taking longer than normal to load. Since DNS translates domain names into IP addresses before a website can load, I investigated whether slow, failed, or suspicious DNS responses were causing the problem.

I captured fresh network traffic from `FrancisHP`, generated a controlled DNS lookup for `youtube.com`, and reviewed the matching queries and responses in Wireshark.

The A, AAAA, and HTTPS records completed successfully in approximately 37–43 milliseconds. I did not find DNS errors, unexpected domains, suspicious returned addresses, or repeated failed requests. Based on the evidence, DNS was not proven to be the cause of the slow browsing, and no security incident was identified.

## Investigation Objective

My objective was to:

- Capture fresh DNS traffic from the Wi-Fi interface.
- Identify the computer and DNS server involved.
- Generate a controlled lookup for `youtube.com`.
- Review the matching DNS queries and responses.
- Identify the returned IPv4 and IPv6 addresses.
- Examine the A, AAAA, and HTTPS record details.
- Compare DNS response times with TTL values.
- Check for errors, repeated requests, or unexpected results.
- Decide whether the activity was normal or suspicious.
- Determine whether containment or escalation was required.

## Alert Validation

The investigation began with a report of slow webpage loading. Before blaming DNS, I needed to validate whether the DNS requests were completing normally.

I checked:

- Which host initiated the request
- Which DNS server answered it
- Whether the requested domain was expected
- Whether the responses matched the original request
- Whether valid IPv4 and IPv6 addresses were returned
- Whether any DNS errors occurred
- Whether the requests were repeatedly failing
- Whether the response times showed a noticeable delay
- Whether the traffic contained suspicious DNS indicators

The captured responses completed successfully in approximately 37–43 milliseconds. The evidence did not confirm a DNS performance problem or a security incident.

## Evidence Collected

| Evidence | Description |
|---|---|
| `01 WireShark Wi-Fi Interface.png` | Active Wi-Fi capture interface |
| `02 DNS Capture Started.png` | Live packet capture before filtering |
| `03 DNS Traffic Filter.png` | DNS display filter and filtered packets |
| `04 Youtube DNS Lookup Results.png` | `nslookup youtube.com` results |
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
| DNS server address | `192.168.1.1` | Source of the DNS responses |
| Investigated domain | `youtube.com` | Domain used for the controlled test |
| Returned IPv4 address | `142.251.211.238` | YouTube A record |
| Returned IPv6 address | `2607:f8b0:4008:80f::200e` | YouTube AAAA record |
| Port | UDP `53` | DNS query and response traffic |
| Protocols | DNS, UDP, IPv4, IPv6 | Protocols reviewed |

## Investigation Timeline

| Step | Action | Result |
|---|---|---|
| 1 | Reviewed the available capture interfaces | Identified Wi-Fi as the active interface |
| 2 | Started a live packet capture | Confirmed packets were moving across the interface |
| 3 | Applied the `dns` display filter | Isolated DNS traffic from the rest of the capture |
| 4 | Ran `nslookup youtube.com` | Received valid IPv4 and IPv6 results from `192.168.1.1` |
| 5 | Applied `dns.qry.name == "youtube.com"` | Isolated the YouTube DNS transactions |
| 6 | Examined the A-record query and response | Verified the IPv4 answer, TTL, status, and response time |
| 7 | Examined the AAAA-record response | Verified the IPv6 answer, TTL, status, and response time |
| 8 | Examined the HTTPS-record response | Verified another successful DNS response |
| 9 | Stopped and saved the packet capture | Preserved the investigation as a `.pcapng` file |
| 10 | Reviewed the evidence for suspicious indicators | Found no DNS errors or clear malicious activity |
| 11 | Made the final decision | Closed the case as benign |

## Evidence and Analysis

### Step 1 — Identified the Active Interface

I opened Wireshark and reviewed the available interfaces. The Wi-Fi activity graph showed live traffic, so I selected Wi-Fi as the correct interface for the capture.

![Wireshark Wi-Fi interface](01%20WireShark%20Wi-Fi%20Interface.png)

### Step 2 — Started the DNS Capture

I started a live capture on the Wi-Fi interface and confirmed that packets were moving across the screen. I started with unfiltered traffic to make sure the interface was capturing normally.

![DNS capture started](02%20DNS%20Capture%20Started.png)

### Step 3 — Filtered the DNS Traffic

I entered the following Wireshark display filter:

```text
dns
```

The green filter bar confirmed that the filter was valid. Wireshark then displayed the DNS packets without unrelated traffic filling the packet list.

![DNS traffic filter](03%20DNS%20Traffic%20Filter.png)

### Step 4 — Generated a YouTube DNS Lookup

I used Command Prompt to generate fresh DNS traffic:

```text
nslookup youtube.com
```

The lookup returned a non-authoritative answer from the local DNS server.

| Lookup Field | Observed Value |
|---|---|
| DNS server | `CR200A.mynetworksettings.com` |
| DNS server address | `192.168.1.1` |
| Requested domain | `youtube.com` |
| Returned IPv4 address | `142.251.211.238` |
| Returned IPv6 address | `2607:f8b0:4008:80f::200e` |
| Answer type | Non-authoritative answer |

My first attempt contained a typo: `nslookuo`. Command Prompt returned a not-recognized error. I corrected it to `nslookup` and completed the lookup successfully.

![YouTube DNS lookup results](04%20Youtube%20DNS%20Lookup%20Results.png)

### Step 5 — Analyzed the DNS Query

I used the following display filter to isolate the DNS traffic related to YouTube:

```text
dns.qry.name == "youtube.com"
```

I selected the A-record query and expanded the DNS query details. The request asked for the IPv4 address associated with `youtube.com`.

The query traveled from `FrancisHP` at `192.168.1.155` to the local DNS server at `192.168.1.1` using destination port `53`.

![DNS query analysis](05%20DNS%20Query%20Analysis.png)

### Step 6 — Analyzed the A-Record Response

I selected the matching A-record response and expanded its answer details.

| A-Record Field | Observed Value |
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

The response came from the DNS server on source port `53` and returned to `FrancisHP`. The YouTube IP address was contained inside the DNS answer. YouTube itself was not the source of the DNS response.

![DNS response analysis](06%20DNS%20Response%20Analysis.png)

### Step 7 — Analyzed the AAAA-Record Response

I selected the AAAA-record response and expanded its answer details.

| AAAA-Record Field | Observed Value |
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

The AAAA record returned a valid IPv6 address. Its TTL was lower than the A-record TTL, meaning this cached answer would expire sooner.

The TTL did not measure how fast the page loaded. It only showed how long the DNS answer could remain cached before another lookup was required.

![DNS record details](07%20DNS%20Record%20Details.png)

### Step 8 — Analyzed the HTTPS DNS Record

I reviewed an HTTPS DNS record for `youtube.com`. This was a separate DNS transaction from the A and AAAA records.

| HTTPS-Record Field | Observed Value |
|---|---|
| Record type | HTTPS (`65`) |
| TTL | `289 seconds` |
| Response status | No error |
| Response time | `42.829100 milliseconds` |

This response also completed without an error. Its response time was under 43 milliseconds and did not show slow DNS resolution during the test.

![HTTPS DNS record analysis](08%20HTTPS%20DNS%20Record%20Analysis.png)

## Normal vs. Suspicious DNS Indicators

| Indicator Reviewed | Normal Activity Observed | Suspicious Activity to Investigate |
|---|---|---|
| Requested domain | Recognizable domain: `youtube.com` | Misspelled, newly registered, random-looking, or unexpected domain |
| DNS server | Approved local resolver: `192.168.1.1` | Requests sent to an unknown or unauthorized DNS server |
| Response status | No errors | Repeated `NXDOMAIN`, timeout, or failed responses |
| Returned addresses | Valid IPv4 and IPv6 responses | Unexpected, inconsistent, or known-malicious addresses |
| Request pattern | Controlled lookup with matching responses | High-volume, repeated, or regularly timed requests |
| Response time | Approximately 37–43 milliseconds | Consistently delayed or timed-out responses |
| Record types | Expected A, AAAA, and HTTPS records | Unusual TXT data, excessive subdomains, or encoded-looking queries |
| Analyst decision | Benign DNS activity | Scope affected hosts and escalate for possible tunneling, malware, or redirection |

## Investigation Findings

- `FrancisHP` used local IPv4 address `192.168.1.155`.
- The local DNS resolver was `CR200A.mynetworksettings.com` at `192.168.1.1`.
- The DNS traffic used UDP port `53`.
- The A record returned IPv4 address `142.251.211.238`.
- The AAAA record returned IPv6 address `2607:f8b0:4008:80f::200e`.
- The A, AAAA, and HTTPS responses completed without errors.
- The observed response times ranged from approximately 37 to 43 milliseconds.
- The A-record TTL was `250 seconds`.
- The AAAA-record TTL was `73 seconds`.
- The HTTPS-record TTL was `289 seconds`.
- The response-time evidence did not show slow DNS resolution during the test.
- I did not observe misspelled domains, unexpected addresses, repeated failures, or other clear malicious indicators.

## Analyst Assessment

The DNS activity appeared normal. The local DNS server returned valid A, AAAA, and HTTPS records for `youtube.com`. All reviewed responses showed a no-error status, and the response times remained below 43 milliseconds.

The TTL values were cache durations, not measurements of network delay. Based on the traffic I reviewed, DNS did not appear to be the cause of the reported slow browsing during this test.

The evidence also did not show suspicious DNS traffic that required containment or escalation. If the browsing problem continued, I would investigate other possible causes, such as Wi-Fi quality, browser performance, system resource usage, or the connection to the destination service.

## Escalation Criteria

I would escalate the investigation if the evidence showed:

- Requests to suspicious or unauthorized domains
- A device using an unapproved external DNS resolver
- DNS responses redirecting the host to unexpected IP addresses
- Repeated failed lookups or abnormal query volume
- Long, encoded, or random-looking subdomains
- DNS activity occurring at regular intervals that could indicate beaconing
- Unusual TXT records or signs of possible DNS tunneling
- The same suspicious domain appearing across multiple hosts
- A domain or returned IP matching known threat intelligence

None of these conditions were identified in the traffic reviewed.

## Actions Taken

- Captured fresh DNS traffic from the active Wi-Fi interface.
- Generated a controlled lookup for `youtube.com`.
- Isolated the DNS traffic using Wireshark display filters.
- Compared the DNS query with its matching responses.
- Reviewed the A, AAAA, and HTTPS record details.
- Recorded the returned addresses, TTL values, response statuses, and response times.
- Checked the traffic for errors and suspicious DNS indicators.
- Preserved the capture as `Case File 02 DNS Analysis.pcapng`.
- Preserved eight supporting screenshots.
- Documented the command typo and successful correction.
- Took no containment action because no malicious activity was identified.
- Did not escalate because the available evidence supported benign DNS activity.

## Final Disposition

| Closure Detail | Result |
|---|---|
| Case status | Closed |
| Severity | Informational |
| Activity classification | Benign DNS activity |
| DNS performance finding | No slow DNS response observed during the test |
| Security finding | No clear malicious DNS activity identified |
| Malicious activity identified | No |
| Containment required | No |
| Escalation required | No |

## Case Closure Notes

I closed Case File 02 after reviewing the saved packet capture and eight supporting screenshots. The evidence showed successful DNS responses for `youtube.com` in approximately 37–43 milliseconds without errors.

The test did not reproduce slow DNS resolution, and I did not find indicators of malicious DNS activity. No containment or escalation was required.

If the user continued experiencing slow browsing, I would expand the investigation to Wi-Fi signal quality, browser performance, system resource usage, and the connection to the destination service.
