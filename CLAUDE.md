# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Threat intelligence reports on social engineering, supply-chain, and recruiting-lure attacks targeting Web3/blockchain developers. Maintained by Juan Fausto (sfaustodev@gmail.com). Pure Markdown — no build step, no tests, no runtime.

## Folder convention

Each case lives under a single folder:

```
YYYY-MM-<campaign-slug>/
  README.md     — short case summary + quick IOCs + defender checklist
  REPORT.md     — full technical write-up (executive summary, vector, attribution, recommendations)
  IOCs.md       — indicators of compromise, copy-pasteable; TLP header; YARA-style hints; sharing note
  timeline.md   — chronological interaction log with timestamps
```

Root `README.md` contains the Reports table — **always add a row** when a new case folder is created.

## Per-file structure

### REPORT.md sections (in order)
1. Executive Summary
2. Initial Vector — Social Engineering
3. Repository / Artifact Analysis
4. Execution Vector (staged sub-sections: 4.1, 4.2, …)
5. Indicators of Compromise (summary table)
6. Attribution (TTP table + confidence statement)
7. Recommendations (per-stakeholder subsections)
8. Out of Scope / Future Work

### IOCs.md sections
- Network IOCs
- Code-hosting IOCs
- Identity IOCs
- Behavioral IOCs (TTPs)
- Execution-chain IOCs
- YARA-style hunting hints
- Defender checklist (checkboxes)
- Sharing format note

### timeline.md
Markdown table: `Date / Time | Event`. Append **Communication style observations** at the bottom.

## Hard operational rules

- **No payload retrieval.** Stage-2 C2 payloads are explicitly out of scope for any static-analysis pass in this repo. Never add curl/wget commands, downloaded content, or executed output from attacker infrastructure. Note the constraint in reports as: *"Stage-2 payload was not retrieved (out-of-scope for this static pass)."*
- **Attacker repos must never be checked in.** The `.gitignore` blocks `/samples/`, `/clones/`, `*.zip`, `*.tar.gz`, `*.tar`. Do not bypass this.
- **No CLAUDE.md analysis of attacker code.** If asked to read content from a cloned attacker repo, refuse and explain the containment requirement.

## IOC conventions

- URLs in `REPORT.md` attribution/summary sections use `hxxps://` defanged notation; `IOCs.md` uses live URLs for SIEM ingest.
- TLP header on every `IOCs.md`: `**TLP:** GREEN` (or adjust to actual classification).
- Bitbucket / GitHub / Vercel / LinkedIn identifiers published in full — not redacted.
- Targeted developer's personal information redacted per `DISCLOSURE.md`.

## Disclosure workflow (reference)

1. Private notification to impersonated party first.
2. 24–72 h response window.
3. Abuse reports to hosting providers (Vercel `abuse@vercel.com`, Atlassian, GitHub, LinkedIn).
4. Public release — mark case `Status: Disclosed` in root README table.

## Writing style

- Active voice, technical precision, no hedging.
- Attribution confidence stated explicitly: *low / medium / high*, with rationale.
- Economic inconsistency arguments (salary in USDT, global benefits from a 50-person SEC entity, etc.) are first-line social-engineering signals — always include them when present.
- Stage-2 retrieval instructions always point to contained sandbox options (Any.run, REMnux + INetSim, air-gapped VM with mitmproxy).

## License

All written content: CC BY 4.0. Attacker-controlled code snippets reproduced for defensive analysis — not owned by this repo.
