Jiraffe is designed for **authorized security testing** in environments such as:

* bug bounty programs
* internal security assessments
* red team operations
* defensive validation

## Safety guarantees

Jiraffe enforces the following guarantees:

### Recon before exploit

Exploitation is never attempted without discovery context.

### Explicit exploitation

No exploit runs implicitly or silently.

### Compatibility awareness

Exploit attempts are gated by version and deployment checks.

### Check-only mode

All exploits support safe validation without execution.

### No auto shells

Jiraffe does not automatically spawn shells or backdoors.

## What Jiraffe deliberately avoids

* blind exploitation
* mass scanning
* payload spraying
* privilege escalation automation

These choices are intentional and non-negotiable.

## Operator responsibility

Jiraffe assumes:

* the operator has authorization
* the operator understands the impact of exploitation
* the operator controls execution

Misuse is outside the project's scope.