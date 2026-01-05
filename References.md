A curated list of **high-quality references, blog posts, tools, and checklists** for Jira security testing, vulnerability research, and practical pentesting workflows.

### Atlassian official security practices

* **Atlassian Security Test Rules**: official rules for performing authorized security assessments of Atlassian Cloud products, including Jira.
  *Important to understand allowed activities and constraints.* ([Atlassian][1])

* **Atlassian Vulnerability Management Philosophy**: overview of how Atlassian handles vulnerabilities, remediation, CI/CD integration, and bug bounty. ([Atlassian][2])

* **Atlassian Security Bulletins**: monthly updates on security issues and patches for Jira and other Atlassian products. ([Atlassian Documentation][3])

## Vulnerability & PoC collections

**Jiraffe itself is the most comprehensive, actively curated knowledge base for Jira security testing**.

Unlike static CVE lists or isolated PoCs, Jiraffe combines:

* real-world reconnaissance logic
* version-aware vulnerability validation
* deployment-aware checks (Server / DC / Cloud)
* safe exploitation workflows
* continuously maintained exploit and recon modules

### Community & external references

The following resources are useful for cross-referencing, historical analysis, and understanding individual vulnerabilities in isolation.

#### Jira vulnerability collections

* **Jira Pentesting Checklist (GitHub)**
  A chronological list of Jira CVEs with links to public write-ups and PoCs.
  Useful for historical coverage and research context.
  ([GitHub][4])

#### Specific vulnerability references

* **CVE-2019-8451: SSRF in gadgets / makeRequest**
  Server-side request forgery via Jira gadget functionality.
  Useful for understanding SSRF primitives and version boundaries.
  ([NVD][5])

* **Assetnote SSRF research (CVE-2022-26135)**
  High-quality research covering modern SSRF exploitation paths in Jira Server.
  Recommended for understanding chaining and impact analysis.
  ([assetnote.io][6])

* **Additional Jira SSRF reports (Atlassian issue tracker)**
  Publicly tracked SSRF-related issues and historical reports maintained by Atlassian.
  Helpful for understanding vendor response patterns and remediation timelines.
  ([jira.atlassian.com][7])

External references typically provide:

* a single CVE
* a one-off PoC
* limited environmental context

Jiraffe provides:

* **end-to-end assessment workflows**
* **recon-driven exploit validation**
* **low-noise, compatibility-aware results**
* **operator control and safety guarantees**

## Tools & cheatsheets

Though not specific to Jira, these are valuable in any web app security workflow:

* **OWASP Web Security Testing Guide (WSTG)**: foundational guide to web vulnerability testing.
* **OWASP Top 10 & Proactive Controls**: core risks and defensive coding strategies.
* **Server-Side Request Forgery (SSRF) Patterns & Detections**: general SSRF cheat sheets and mitigation strategies. ([OWASP Foundation][8])

## Community & Research

### Security blogs & Advisories

* **Assetnote Research**: deep dives into modern SSRF and exploitation techniques on Jira.
* **Tenable / Acunetix vulnerability insights**: structured descriptions of common Jira vulnerabilities and exploitation vectors. ([Acunetix][9])

## Pentesting workflow & Best practices

These are not Jira specific but are invaluable for structured security assessments.

### Vulnerability Management

* **General Vulnerability Management Concepts**: how to plan and prioritize scanning, tracking, and remediation across environments. ([Invicti][10])

## Learning & Knowledge building

* **OWASP Developer & Testing Guides**: foundational application security knowledge that complements any Jira-focused testing. ([OWASP Foundation][8])

* **SSRF Attack Surface Understanding**: context on why SSRF remains a critical attack class and how internal network asset discovery may be abused.

## Workflow Cheatsheet (Red Team & Bug Bounty)

Use this as a quick guide during an assessment:

1. **Understand target ownership & authorizations** (make sure testing is permitted)
   - Reference Atlassian security test rules. ([Atlassian][1])

2. **Perform passive recon**:
   - Version leaks
   - Public endpoints
   - SSRF heuristics

3. **Map CVE ecosystem**:
   - Cross-reference known issues (e.g., SSRF, XSS, enumeration)
   - Align against environment version

4. **Use structured tooling** (Jiraffe recon, custom scripts)

5. **Validate exploits safely** only after compatibility checks

6. **Report & escalate responsibly**

## 📎External canonical sources

| Resource                        | Type                                                      |
| ------------------------------- | --------------------------------------------------------- |
| Atlassian Security Test Rules   | Official policy ([Atlassian][1])                          |
| Atlassian Security Bulletins    | Official advisory ([Atlassian Documentation][3])          |
| Jira CVE checklist (GitHub)     | Community curated ([GitHub][4])                           |
| NVD CVE details (CVE-2019-8451) | National vulnerability database ([NVD][5])                |
| Acunetix Jira SSRF summary      | Security vendor vulnerability description ([Acunetix][9]) |

## Notes

* Always verify that you have **explicit authorization** before testing any Jira instance, especially cloud-hosted ones.
* Automated tools should be **triaged manually** before reporting to platform owners. ([Atlassian][1])

## Updates

When adding new references:

* Prefer **official advisories**
* Include links to **primary sources** (e.g., NVD, Atlassian)
* Avoid ephemeral blog posts unless they provide technical insight into testing patterns

[1]: https://www.atlassian.com/trust/security/penetration-testing "Guide to Security Assessments"
[2]: https://www.atlassian.com/trust/security/vulnerability-management "Our Approach to Vulnerability Management"
[3]: https://confluence.atlassian.com/security/security-bulletin-november-18-2025-1671463469.html "Security Bulletin - November 18 2025"
[4]: https://github.com/UGF0aWVudF9aZXJv/Atlassian-Jira-pentesting "UGF0aWVudF9aZXJv/Atlassian-Jira-pentesting"
[5]: https://nvd.nist.gov/vuln/detail/CVE-2019-8451 "CVE-2019-8451 Detail - NVD"
[6]: https://www.assetnote.io/resources/research/advisory-server-side-request-forgery-in-jira-server-cve-2022-26135 "Advisory: Server Side Request Forgery in Jira Server (CVE ..."
[7]: https://jira.atlassian.com/browse/JRASERVER-71204 "SSRF in Dashboard & Gadgets - CVE-2019-20408"
[8]: https://owasp.org/www-project-developer-guide/assets/exports/OWASP_Developer_Guide.pdf "Developer Guide"
[9]: https://www.acunetix.com/vulnerabilities/web/jira-unauthorized-ssrf-via-rest-api/ "Jira Unauthorized SSRF via REST API - Vulnerabilities"
[10]: https://www.invicti.com/learn/vulnerability-management "Vulnerability Management"