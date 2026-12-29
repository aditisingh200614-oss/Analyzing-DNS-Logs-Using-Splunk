# SPL Queries – DNS Log Analysis

This document contains the Search Processing Language (SPL) queries used during the DNS log investigation.

## 1. Verify DNS Log Ingestion

**Objective:** Check whether DNS events were successfully ingested into Splunk.

```spl
index=* OR index=* sourcetype=dns_logs
```

**Observation:** DNS events were successfully retrieved from the main index.

## 2. View Sample DNS Events

**Objective:** Understand the structure and contents of the raw DNS logs.

```spl
index=* OR index=* sourcetype=dns_logs
| head 10
```

**Observation:** Examined sample events and identified relevant DNS information.

## 3. Identify Unique Domains

**Objective:** List unique domain values present in the dataset.

```spl
index=* OR index=* sourcetype=dns_logs
| table domain
| dedup domain
```

**Observation:** Identified distinct domain names for further analysis.

## 4. Identify Frequently Queried Domains

**Objective:** Find the domains with the highest query counts.

```spl
index=* OR index=* sourcetype=dns_logs
| stats count by domain
| sort - count
| head 20
```

**Observation:** Frequently queried domains included Microsoft, Google and Apple services.

## 5. Identify Low-Frequency Domains

**Objective:** Find domains with five or fewer matching events.

```spl
index=* OR index=* sourcetype=dns_logs
| stats count by domain
| where count <= 5
| sort count
| head 20
```

**Observation:** Several low-frequency entries were reverse DNS names ending in `in-addr.arpa`. These were not automatically considered malicious.

## 6. Analyse DNS Record Types

**Objective:** Understand the distribution of DNS record types.

```spl
index=* OR index=* sourcetype=dns_logs
| stats count by record
| sort - count
```

**Observation:** A, NB, AAAA and PTR were among the frequently observed record types. AXFR entries were also observed and considered for further investigation.

## 7. Analyse DNS Response Codes

**Objective:** Examine the occurrence of different DNS response codes.

```spl
index=* OR index=* sourcetype=dns_logs
| rex field=_raw "(?<dns_response>NOERROR|NXDOMAIN|REFUSED)"
| stats count by dns_response
| sort - count
```

**Observation:**

- NXDOMAIN: 50,330
- NOERROR: 2,655
- REFUSED: 1,797

Repeated NXDOMAIN responses were selected for further investigation.

## 8. Investigate Domains Associated with NXDOMAIN

**Objective:** Identify domains appearing in events containing NXDOMAIN.

```spl
index=* OR index=* sourcetype=dns_logs NXDOMAIN
| stats count by domain
| sort - count
| head 20
```

**Observation:** Several domains were identified with repeated NXDOMAIN matches. Their activity was examined further rather than automatically treating them as malicious.

## 9. Investigate a Specific Domain

**Objective:** Examine individual DNS events associated with `creativecommons.org`.

```spl
index=* OR index=* sourcetype=dns_logs "NXDOMAIN" domain="creativecommons.org"
| table _time domain src_ip dst_ip record _raw
| head 10
```

**Observation:** Repeated requests were observed involving the same source and destination IP addresses, with A and AAAA record types.

## 10. Investigate Domains Queried by a Source IP

**Objective:** Examine the domains associated with a particular source IP address.

```spl
index=* OR index=* sourcetype=dns_logs src_ip="192.168.204.70"
| stats count by domain
| sort - count
```

**Observation:** Examined the domain activity associated with the selected source IP to understand its DNS query patterns.

---

## Summary

These SPL queries were used to explore DNS events, analyse domain frequencies, examine record types and response codes, and investigate selected DNS activity.

The results helped identify patterns that warranted further examination, although no confirmed malicious activity was established from this dataset.
