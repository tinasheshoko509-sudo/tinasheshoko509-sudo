<!--
  GitHub profile README.
  To use: create a repo named exactly `tinasheshoko509-sudo` (same as your
  username), add this file as its README.md, and push. GitHub shows it at the
  top of your profile. Fill the two TODO links once the SCA and supply-chain
  repos exist.
-->

# Tinashe Shoko | Application & AI Security Engineer

SAST · DAST · SCA · supply-chain · LLM red-teaming · self-built tooling
benchmarked vs Semgrep & OWASP ZAP · OWASP Top 10 · OWASP LLM Top 10 · MITRE ATLAS

I build security tooling the way the discipline actually splits: static code
analysis, live attack testing, dependency and supply-chain defence, and AI/LLM
red-teaming. Each repository below is a small, readable, dependency-free
re-implementation of one component of a larger security platform I built
(**SentinelShield**), benchmarked against the standard free tool for its class on
**public** practice apps.

Every benchmark below is scored against a frozen answer sheet written **before**
any scan, with nothing on the sheet taken from a tool's output. The sheets are
published in each repo so the numbers can be re-run and checked.

## Projects

| Project | What it does | Measured on public apps | Repo |
|---|---|---|---|
| **Broken Access Control Probe** (DAST) | Replays each request as the wrong user to prove which endpoints skip their authorization check | **80%** of real holes vs OWASP ZAP's **27%** | [broken-access-control-probe](https://github.com/tinasheshoko509-sudo/broken-access-control-probe) |
| **Static Code Security Scanner** (SAST) | Reads source and flags injection, SSRF, secrets and weak crypto with per-file taint tracking; emits SARIF for the GitHub Security tab | **63%** of 71 holes vs Semgrep's **28%** | [static-code-security-scanner](https://github.com/tinasheshoko509-sudo/static-code-security-scanner) |
| **Dependency Vulnerability Monitor** (SCA) | Parses the full lockfile dependency tree, matches every library-version against OSV, prioritises by CISA KEV and EPSS | **138 vulnerable libraries / 368 CVEs** found in OWASP NodeGoat | [Dependency-Vulnerability-Monitor-SCA](https://github.com/tinasheshoko509-sudo/Dependency-Vulnerability-Monitor-SCA) |
| **Supply-Chain Code-Integrity Monitor** | Flags malicious code insertions (credential exfiltration, obfuscation, shell, crypto-mining, install hooks) on every diff | **~89%** of payload-bearing malware in the Datadog public dataset | [Supply-Chain-Code-Integrity-Monitor](https://github.com/tinasheshoko509-sudo/Supply-Chain-Code-Integrity-Monitor) |

> Benchmarks come from the full platform; each public repo is a lite,
> dependency-free re-implementation of that component. Results on private client
> systems are deliberately excluded; only public, intentionally-vulnerable apps
> are shown.

## I also work as an AI-Native Software Developer & AI Automation Specialist

This profile highlights my security work, but it is not all I do. I also work as an
**AI-Native Software Developer**, building production web apps, APIs and AI
integrations, and as an **AI & Automation Specialist**, building LLM-powered workflows
and automations for client teams (n8n, Make.com, GoHighLevel, LLM APIs). Selected
public work:

| Project | What it is | Repo |
|---|---|---|
| **Onyx Logic** | An AI workbench for automation builders (n8n, Make.com, GoHighLevel): finds credentials, builds HTTP requests, reads API docs and plans whole workflows, checking every answer against the real documentation instead of guessing from memory | [onyx-logic-showcase](https://github.com/tinasheshoko509-sudo/onyx-logic-showcase) |

## Frameworks & standards I work to

OWASP Top 10 · OWASP WSTG · CWE Top 25 · MITRE ATT&CK · CISA KEV · FIRST EPSS ·
SLSA / OpenSSF · CVSS · SARIF

## How I measure

I don't count alerts. For every target I write the list of real holes first, from
the author's published list, reading the code, known dependency CVEs and the OWASP
checklists, then confirm each by hand. Only then does a tool run, scored once
against that frozen list, false alarms included. The method, and an honest account
of what each tool still misses, is written up in each repo's `docs/`.
