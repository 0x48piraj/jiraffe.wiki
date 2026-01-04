
# Recon Module Development

## Purpose of recon modules

Recon modules are **non-exploit checks** designed to identify:

* weak signals
* misconfigurations
* conditions that may enable exploitation

They are intentionally passive or minimally invasive.

## Recon module lifecycle

Recon modules subclass `ReconModule` and implement:

```python
class ReconModule(ABC):
    name: str
    severity: Severity
    description: str

    def run(self) -> bool:
        """Return True if condition is present"""
```

Execution order:

1. `banner()` (handled by base class)
2. `run()`

## Required attributes

Every recon module must define:

* `name`: Human-readable name
* `severity`: Impact level if condition is present
* `description`: Short explanation of the finding

## Return value semantics

The `run()` method must return:

* `True` = condition detected
* `False` = condition not detected

The return value is used for reporting only, it does not trigger exploitation.

## What recon modules should do

✅ Allowed:

* GET requests
* header inspection
* metadata checks
* unauthenticated access validation
* safe REST queries

❌ Not allowed:

* state changes
* data modification
* exploit payloads
* destructive actions

## Adding a new recon module

1. Create a new file under `jiraffe/recons/`
2. Subclass `ReconModule`
3. Implement metadata and `run()`
4. No registry updates required — modules are discovered dynamically

## Design principles

Recon modules should be:

* low-noise
* deterministic
* safe to run repeatedly
* independent of exploit logic