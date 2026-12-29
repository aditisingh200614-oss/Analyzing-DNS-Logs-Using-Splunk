# DNS Log Analysis and Investigation Using Splunk SIEM

## Project Overview

This project focuses on analysing DNS logs using Splunk SIEM to understand DNS query patterns, identify unusual activity and investigate potentially suspicious behaviour.

The investigation involved ingesting DNS logs, analysing extracted fields, examining DNS response codes and investigating frequently queried domains.

## Objectives

- Ingest DNS logs into Splunk.
- Extract and analyse relevant DNS fields.
- Identify frequently queried domains.
- Examine DNS record types and response codes.
- Investigate repeated NXDOMAIN responses.
- Analyse DNS activity associated with source IP addresses.

## Tools and Technologies

- Splunk Enterprise
- Search Processing Language (SPL)
- DNS log dataset

## Investigation Activities

1. DNS log ingestion into Splunk.
2. DNS field extraction and validation.
3. Domain frequency analysis.
4. DNS record type analysis.
5. DNS response code analysis.
6. Investigation of repeated NXDOMAIN responses.
7. Source IP and domain activity analysis.

## Key Findings

- Analysed DNS events and identified frequently queried domains.
- Observed 50,330 NXDOMAIN, 2,655 NOERROR and 1,797 REFUSED matches using the response extraction query.
- Identified 440 AXFR record entries.
- Investigated repeated NXDOMAIN requests involving selected domains.
- Examined source IP addresses and their associated domain activity.

## Investigation Conclusion

The analysis identified DNS patterns and activities that were worth investigating further. However, the available dataset did not provide sufficient evidence to confirm malicious activity or a security compromise.

No confirmed malicious activity was identified during this investigation.

## Dataset Information

The project uses a historical DNS log dataset containing events dated March 2012. The dataset was used for learning and practising DNS log analysis in Splunk.

## Repository Contents

- `README.md` – Project overview and investigation summary.
- `queries.md` – SPL queries and their explanations.
- `findings.md` – Detailed observations and investigation results.
- `Screenshots/` – Evidence from Splunk investigations.
