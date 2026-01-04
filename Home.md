# Jiraffe

<p align="center">
  <img alt="Jiraffe" src="https://raw.githubusercontent.com/0x48piraj/Jiraffe/master/assets/jiraffe-cover.png"><br>
  <b>Jiraffe 🦒 - One stop place for Jira security reconnaissance and exploitation in your proximity</b><br>
</p>

<p align="center">
  <a href="#overview">Overview</a>
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#design-philosophy">Design philosophy</a>
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#architecture">Architecture</a>
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#getting-started">Getting started</a>
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/0x48piraj/Jiraffe/wiki">Documentation</a>
</p>

## Overview

**Jiraffe** is a modern security reconnaissance and controlled exploitation framework for **Atlassian Jira** deployments.

It is designed for security professionals who care about:

- correctness over noise
- signal quality over automation
- explicit control over exploit execution
- clean separation between discovery and exploitation

Jiraffe focuses on identifying **misconfigurations, exposed APIs, weak signals, and known vulnerabilities** across Jira Server, Data Center, and cloud-hosted environments.

## Design philosophy

Jiraffe follows a **recon-first, exploit-second** model.

Reconnaissance modules:
- are passive or minimally invasive
- identify conditions that may enable exploitation
- do **not** modify target state
- provide context before exploitation is attempted

Exploit modules:
- are explicit and opt-in
- validate compatibility before execution
- support safe “check-only” modes
- never auto-execute shells or payloads

This philosophy ensures assessments remain **accurate, controlled, and defensible**, especially in bug bounty, internal security reviews, and red-team engagements.

## Architecture

Jiraffe is intentionally modular.

### Core components

- **Recon modules**
  - Passive discovery and weak-signal detection
  - No exploitation logic
  - Loaded dynamically at runtime

- **Exploit modules**
  - CVE-mapped vulnerability validation
  - Optional exploitation with safety controls
  - Compatibility-aware (version & deployment checks)

- **Shared helpers**
  - Jira version detection
  - Deployment type detection (Server / DC / Cloud)
  - AWS hosting heuristics
  - SSRF helpers for metadata and IAM enumeration

This separation allows reconnaissance and exploitation to evolve independently without coupling or unsafe defaults.

## What Jiraffe is *not*

❌ A mass-scanner<br/>
❌ A "one-click RCE" tool<br/>
❌ An automatic shell dropper<br/>
❌ A noisy exploitation framework<br/>

Jiraffe is designed to **assist informed decision-making**, not replace it.

## Getting started

Install via pip (recommended):

```bash
pip install jiraffe
```

Or install from source:

```bash
git clone https://github.com/0x48piraj/jiraffe.git
cd jiraffe
python3 setup.py install
```

Run:

```python
$ python3 -m jiraffe --help

usage: jiraffe [-h] [-t https://jira.company.com]


                                                                           /)/)
                                                                          ( ..\
      ___  __      _______        __       _______   _______   _______    /'-._)
     |   ||  \    /       \      /  \     /       | /       | /       |  /#/ v2.1.5
     ||  |||  |  |:        |    /    \   (: ______)(: ______)(: ______) /#/  @03C0
     |:  ||:  |  |_____/   )   /' /\  \   \/    |   \/    |   \/    |
  ___|  / |.  |   //      /   //  __'  \  // ___)   // ___)   // ___)_
 /  :|_/ )/\  |\ |:  __   \  /   /  \\  \(:  (     (:  (     (:       |
(_______/(__\_|_)|__|  \___)(___/    \___)\__/      \__/      \_______)


optional arguments:
  -h, --help            show this help message and exit
  -t https://jira.company.com, --target https://jira.company.com
                        Target Jira instance URL
  -a, --auto            Automatic mode
  --check-only, --dry-run
                        Only check for vulnerabilities, do not run exploits
  --list-exploits
  --cmd CMD             Command for CVE-2019-11581
  --ssrf SSRF           SSRF target URL
  --user-agent USER_AGENT
                        Custom User-Agent header
  --severity {LOW,MEDIUM,HIGH,CRITICAL,INFO}
                        Run only exploits of this severity
  --json                Output results in JSON format (for automation / scripting)
  --insecure            Disable TLS certificate verification (allow self-signed HTTPS)
  -v, --verbose         Enable verbose output (debug information)

$ python3 -m jiraffe -t https://jira.example.com
$ python3 -m jiraffe -t https://jira.example.com --auto
$ python3 -m jiraffe --list-exploits
```
