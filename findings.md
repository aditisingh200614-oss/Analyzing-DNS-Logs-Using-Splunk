# Investigation Findings – DNS Log Analysis

## 1. Dataset Overview

- **Data source:** Historical DNS log dataset
- **Dataset date:** March 2012
- **SIEM platform:** Splunk Enterprise
- **Index:** main
- **Sourcetype:** dns_logs

DNS events were successfully ingested into Splunk and analysed using SPL queries.

## 2. Domain Analysis

Frequently queried domains included:

- teredo.ipv6.microsoft.com
- tools.google.com
- www.apple.com
- time.apple.com
- safebrowsing.clients.google.com
- imap.gmail.com

These domains were associated with commonly used services. Their high query counts alone did not indicate malicious activity.

## 3. DNS Response Code Analysis

The response extraction query returned the following results:

| Response | Count |
|---|---:|
| NXDOMAIN | 50,330 |
| NOERROR | 2,655 |
| REFUSED | 1,797 |

**Observation:**

NXDOMAIN was the most frequently observed response. Repeated unsuccessful DNS lookups can have several explanations, including application retries, incorrect domain names and misconfiguration.

Further investigation was necessary before drawing any security conclusions.

## 4. DNS Record Type Analysis

The following record types were observed:

| Record type | Count |
|---|---:|
| A | 212,477 |
| NB | 77,199 |
| AAAA | 54,519 |
| PTR | 53,017 |
| TXT | 12,870 |
| SRV | 12,268 |
| AXFR | 440 |
| SOA | 346 |
| MX | 169 |
| NS | 43 |
| HINFO | 30 |
| NAPTR | 27 |

**Observation:**

A records were the most frequently observed record type. AXFR entries were also identified and considered noteworthy because DNS zone transfer activity can be relevant to security investigations.

However, the record count alone does not establish whether an unauthorised zone transfer occurred.

## 5. NXDOMAIN Investigation

The investigation examined domains associated with NXDOMAIN responses.

Some of the observed domains included:

- creativecommons.org
- www.dokuwiki.org
- www.php.net
- api.twitter.com
- www.splunk.com
- api.facebook.com

A closer examination of creativecommons.org showed repeated requests involving the same source and destination IP addresses, with A and AAAA record types.

This could be consistent with repeated application lookups or retries. The available evidence was insufficient to establish malicious behaviour.

## 6. Source IP Investigation

Source IP activity was examined to understand which domains were being queried by selected hosts.

The analysis helped identify patterns of DNS requests associated with individual source IP addresses.

## 7. Security Assessment

The investigation identified some activities worth examining further:

- High numbers of NXDOMAIN matches.
- Repeated requests involving selected domains.
- AXFR record entries.
- Concentrated DNS activity from selected source IP addresses.

These observations were treated as investigation leads rather than confirmed security incidents.

No confirmed malicious domains, vulnerabilities or security compromises were established using the available dataset.

## 8. Final Conclusion

This project provided practical experience in DNS log analysis using Splunk SIEM.

The investigation covered log ingestion, field extraction, domain analysis, DNS record type analysis, response code analysis and source IP investigation.

Although some DNS patterns warranted further examination, the available evidence did not establish malicious activity.

The project demonstrates the use of SIEM searches and structured investigation techniques to understand network activity and assess potentially unusual behaviour.
