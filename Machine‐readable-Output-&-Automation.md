Jiraffe provides **structured, machine-readable output** designed for:

* automation
* scripting
* CI pipelines
* defensive tooling
* reproducible security assessments

This output is intentionally **stable, explicit, and low-noise**, enabling Jiraffe to integrate cleanly into automated workflows without brittle parsing.

## Enabling structured output

Machine-readable output is enabled using the `--json` flag:

```bash
python3 -m jiraffe -t https://jira.example.com --json
```

When enabled:

* all results are emitted as JSON
* human-oriented banners and formatting are suppressed
* output is written to `stdout`

## Output structure

Jiraffe emits a single JSON object with the following structure:

```json
{
  "target": "https://jira.example.com",
  "results": [
    {
      "type": "recon",
      "name": "Unauthenticated serverInfo access",
      "severity": "MEDIUM",
      "found": true
    },
    {
      "type": "exploit",
      "cve": "CVE-2019-11581",
      "severity": "CRITICAL",
      "vulnerable": false
    }
  ]
}
```

## Top-level fields

### `target`

* The normalized target URL
* Always present
* Matches the internally validated target

### `results`

An ordered list of executed modules (recon and exploit).

The order reflects execution order.

## Recon result objects

Recon results contain:

| Field      | Description       |
| ---------- | ----------------- |
| `type`     | Always `"recon"`  |
| `name`     | Recon module name |
| `severity` | Severity level    |
| `found`    | Boolean signal    |

Example:

```json
{
  "type": "recon",
  "name": "Unauthenticated serverInfo access",
  "severity": "MEDIUM",
  "found": true
}
```

## Exploit result objects

Exploit results contain:

| Field        | Description               |
| ------------ | ------------------------- |
| `type`       | Always `"exploit"`        |
| `cve`        | CVE identifier            |
| `severity`   | Severity level            |
| `vulnerable` | Boolean validation result |

Example:

```json
{
  "type": "exploit",
  "cve": "CVE-2019-11581",
  "severity": "CRITICAL",
  "vulnerable": false
}
```

## Boolean semantics (important)

Jiraffe uses **explicit booleans**:

* `true` → condition detected / appears vulnerable
* `false` → condition not detected

A `false` value does **not** imply:

* security
* absence of risk
* exploit impossibility

Results must always be interpreted in context.

## Stability guarantees

Jiraffe makes the following guarantees about structured output:

* field names are stable across versions
* booleans remain booleans
* ordering is deterministic
* no color codes or formatting appear in JSON mode

Breaking changes to output structure are treated as **compatibility changes**.

## CI & automation examples

### Example: CI validation

```bash
python3 -m jiraffe -t "$TARGET" --check-only --json > result.json
```

Consume results in CI tooling:

* fail builds on `vulnerable: true`
* flag `found: true` recon signals
* archive JSON as assessment artifact

### Example: jq filtering

```bash
jq '.results[] | select(.type=="exploit" and .vulnerable==true)' result.json
```

## Why structured output matters

Machine-readable output enables:

* reproducible assessments
* safe automation
* integration with defensive tooling
* auditability of results

This design avoids:

* fragile text parsing
* false positives from formatting changes
* implicit interpretation

Structured output in Jiraffe is:

* explicit
* minimal
* deterministic
* automation-friendly

## Summary

Jiraffe's machine-readable output allows it to function as:

* a CLI tool
* an automation component
* a CI signal generator
* a defensive validation engine

without compromising correctness or safety.