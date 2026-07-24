# 2026-07 — `tiri-group` GitLab Lure / Contagious Interview

**Date observed:** July 24, 2026
**Status:** Disclosed — abuse reports filed 2026-07-24 (GitLab, `tiiny.site`, LinkedIn, Notion)
**Campaign cluster:** Contagious Interview / Operation Dream Job
**Attribution:** Lazarus Group / APT38 (DPRK-aligned) — TTP overlap, medium confidence

## TL;DR

A "take-home assignment" was delivered to a blockchain developer as a GitLab repository at `gitlab.com/tiri-group/assignment`. The repository contains a complete, functional, legitimate-looking **school management system** — an Express/PostgreSQL backend and a React/Vite frontend, roughly 400 files — committed in a single commit titled `Add backend part`.

The volume is camouflage. Static analysis confirmed a **remote code execution dropper** hidden in one backend utility file, wired to fire during normal application startup:

1. `backend/src/utils/apiErrorHandler.js` — a file named like an error handler, which instead fetches a base64-obscured URL and evaluates the response as code
2. `new Function("require", <base64-decoded remote string>)(require)` — compiles attacker-controlled JavaScript and **injects `require`**, granting the payload `child_process`, `fs`, `os`, and `net`
3. `backend/src/modules/departments/department-module.js` — calls a request designed to fail at module load, so control lands in `catch`, which invokes the dropper. **The malicious execution is disguised as ordinary error handling.**

Stage-2 payload was not retrieved (out-of-scope for this static pass).

## Files in this case

| File | Purpose |
|---|---|
| [`REPORT.md`](./REPORT.md) | Full technical write-up |
| [`IOCs.md`](./IOCs.md) | Indicators of compromise — copy-pasteable |
| [`timeline.md`](./timeline.md) | Chronology of the actor's interaction |

## Quick IOCs

- **C2 URL:** `hxxps://chocolate-keri-49[.]tiiny[.]site/index.json`
- **Base64 of C2 URL (as embedded):** `aHR0cHM6Ly9jaG9jb2xhdGUta2VyaS00OS50aWlueS5zaXRlL2luZGV4Lmpzb24=`
- **Lure repo:** `gitlab.com/tiri-group/assignment`
- **GitLab group:** `tiri-group`
- **Tip commit:** `e1bd89a` — `Add backend part`
- **Dropper file:** `backend/src/utils/apiErrorHandler.js`
- **Trigger file:** `backend/src/modules/departments/department-module.js`
- **Stage-2 JSON key:** `model` (base64-encoded JavaScript)

See [`IOCs.md`](./IOCs.md) for the full list.

## For defenders

If you've been sent a take-home assignment as a large, single-commit Node.js project from a group or workspace with no history:

1. **Never run `npm install`, `npm start`, `npm run dev`, or any script.** In this case the payload does not need an install hook — it fires from module-level code during normal server boot.
2. **Grep before you run anything:**
   ```bash
   grep -rnE "new Function\(|eval\(|atob\(|Buffer\.from\([^)]*base64" \
     --include=*.js --include=*.ts . | grep -v node_modules
   ```
3. **Read every file whose name promises to be boring.** `apiErrorHandler`, `validator`, `logger`, `config`, and `middleware` are the preferred hiding places precisely because reviewers skim them.
4. **Treat a `try`/`catch` that calls an imported helper as executable surface**, not as error handling.
5. **Distrust volume.** A single commit containing a full-stack application is not a work sample — it is a copied project with something added to it.

Additional smells present in this sample, useful as a triage triad:

- `.env` files **committed** to the repository (both `backend/` and `frontend/`)
- A deprecated dependency (`request`) declared in `package.json` and **never imported** — filler to pad the dependency list
- Roughly 400 files across a full-stack application in **one** commit with a vague message

If you already ran it: assume host compromise. Rotate SSH keys, all dev tokens (GitHub/GitLab/Bitbucket, npm/PyPI/cargo), browser-stored credentials, cloud credentials, and **any wallet seed phrases stored on or accessed from the host**. Wipe and reinstall the OS.

## Note on the `tiri-group` / Tirios naming

This repository already documents [`2026-04-tirios-contagious-interview`](../2026-04-tirios-contagious-interview), a lure that impersonated **Tirios Corporation**. The GitLab group name here — `tiri-group` — resembles that brand.

That resemblance is recorded as a **tracking note, not a finding**. The delivery platform, hosting provider, and execution chain differ substantially between the two cases. See §6 of [`REPORT.md`](./REPORT.md) for the confidence assessment.

## Disclosure

The workflow in [`DISCLOSURE.md`](../DISCLOSURE.md) completed on 2026-07-24. No company is named or impersonated in this campaign — the private-notification step was not applicable. Abuse reports were submitted in parallel to GitLab (`tiri-group` / `assignment`), `tiiny.site` (`chocolate-keri-49`), LinkedIn Trust & Safety (persona profile), and Notion ("Rust Skill Test" page). If a brand association surfaces later — for example through the `tiri` / Tirios naming resemblance tracked in §6 of the report — the affected party is a victim of impersonation, not a participant.
