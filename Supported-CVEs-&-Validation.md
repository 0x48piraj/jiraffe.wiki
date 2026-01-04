## How CVEs are handled

Jiraffe treats CVEs as **validation targets**, not exploitation guarantees.

Each exploit module represents:

* a specific vulnerability
* a known compatibility window
* a controlled validation path

## Compatibility enforcement

Before running an exploit, Jiraffe checks:

* Jira version range
* deployment constraints
* known incompatibilities

Incompatible targets:

* produce warnings
* do not silently fail
* do not produce false positives

## Current supported vulnerabilities

| CVE            | Severity | Affected versions         | Description               |
| -------------- | -------- | ------------------------- | ------------------------- |
| CVE-2017-9506  | HIGH     | ≤ 7.3.5                   | OAuth IconUriServlet SSRF |
| CVE-2019-8449  | LOW      | 2.1 – 8.3.4               | Username enumeration      |
| CVE-2019-8451  | HIGH     | >=7.6.0,<7.13.9 and >=8.0.0,<8.4.0 | Pre-auth SSRF             |
| CVE-2019-11581 | CRITICAL | < 7.6.14                  | SSTI leading to RCE       |

## Important notes

* A "vulnerable" result means **conditions appear exploitable**
* A "not vulnerable" result does not imply security
* Results must always be interpreted in context

## Why this approach

This model avoids:

* misleading claims
* exploit-driven bias
* false confidence

It prioritizes **accuracy over impact**.