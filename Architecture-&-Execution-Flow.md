Jiraffe follows a **deterministic, recon-first execution model** designed to minimize noise, prevent invalid checks, and ensure exploits are only attempted when context supports them.

Execution is intentionally linear and explicit, there is no hidden automation.

## High-level flow

1. **Target validation**
2. **Target normalization**
3. **Host & environment discovery**
4. **Jira detection**
5. **Version & deployment detection**
6. **Reconnaissance phase**
7. **Exploit compatibility checks**
8. **Optional exploitation**
9. **Result reporting (human / JSON)**

Each stage gates the next.

## Detailed execution stages

### 1. Target validation

The provided target URL is validated to ensure:

* a supported scheme (`http` / `https`)
* a resolvable network location

Invalid targets fail fast.

### 2. Target normalization

Targets are normalized using `uparse()`:

* scheme and hostname are preserved
* query strings and fragments are removed
* trailing slashes are normalized

This ensures consistent behavior across modules.

### 3. Host discovery

Jiraffe attempts to resolve:

* IP address
* reverse DNS (if available)

This provides early context for:

* cloud vs on-prem hints
* AWS heuristics
* infrastructure awareness

Failures are tolerated and do not halt execution.

### 4. Jira detection

Before running any modules, Jiraffe verifies the target appears to be Jira using multiple heuristics:

* Atlassian-specific DOM markers
* Jira JavaScript artifacts
* HTML content signals

If the target does not appear to be Jira, execution stops.

This prevents:

* false positives
* invalid exploit attempts
* misleading results

### 5. Version & deployment detection

Jiraffe attempts best-effort detection of:

* Jira version
* deployment type (Server / Data Center / Cloud)

Sources include:

* HTML metadata
* REST APIs
* legacy markers

Failures are tolerated: detection is opportunistic, not mandatory.


### 6. Reconnaissance phase

Recon modules are executed first.

Recon modules:

* do not modify target state
* do not exploit vulnerabilities
* provide weak signals and context

Examples:

* unauthenticated access checks
* information disclosure
* misconfiguration detection

Recon results may influence exploit decisions but do not automatically trigger exploitation.

### 7. Exploit compatibility checks

Before running an exploit, Jiraffe validates:

* Jira version compatibility
* deployment constraints
* known incompatibilities

Incompatible exploits:

* are clearly warned about
* are not silently skipped or forced

This avoids:

* false vulnerability claims
* exploit crashes
* misleading output

### 8. Exploitation

Exploitation occurs only when:

* explicitly selected (interactive or auto)
* compatibility checks are passed or acknowledged
* `--check-only` is not enabled

Exploit modules follow a strict lifecycle:

1. `check()`
2. optional `exploit()`

### 9. Output & reporting

Results are collected uniformly and can be emitted as:

* human-readable output
* structured JSON for automation or CI

No hidden state is retained.

## Why this matters

This architecture ensures Jiraffe remains:

* predictable
* auditable
* suitable for professional security work
* resistant to accidental misuse
