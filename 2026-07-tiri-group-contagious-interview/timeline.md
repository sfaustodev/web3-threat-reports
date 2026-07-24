# Timeline — `tiri-group` GitLab Assignment Lure

All times approximate, in target's local timezone (BRT, UTC−3) unless noted.

> ⚠️ **Incomplete.** Rows marked TODO must be filled from the message thread before publication. The analysis rows are confirmed.

| Date / Time | Event |
|---|---|
| **⚠️ TODO** | Initial contact from recruiter persona. Record channel, persona name, and the pitch as delivered. |
| **⚠️ TODO** | Role description provided. Record stated company, product, stack, and any compensation or benefits figures. |
| **⚠️ TODO** | CV requested / submitted. Record which CV variant was sent. |
| **⚠️ TODO** | Hiring process outlined. Record the number of stages and where the technical assessment sits. |
| **⚠️ TODO** | Assessment proposed. Record framing, any stated time limit, and any urgency applied. |
| **⚠️ TODO** | Lure repository delivered: `gitlab.com/tiri-group/assignment` (SSH and HTTPS clone URLs both provided). |
| **2026-07-24** | Target flagged the repository as suspicious **before executing anything**. Initial triage of `backend/package.json` noted the deprecated unused `request` dependency and a project scale inconsistent with the stated commit count. |
| **2026-07-24** | **Static analysis performed** in an isolated container. Shallow clone (`--depth 1`); no `npm install`, no `node`, no lifecycle scripts executed. |
| **2026-07-24** | Dropper identified at `backend/src/utils/apiErrorHandler.js`. C2 URL recovered from the embedded base64 literal. |
| **2026-07-24** | Trigger chain traced: `routes/v1.js` → `department-module.js` module-scope `initializeHandler()` → failing request → `catch` → dropper. Compromise confirmed to require only `npm start`. |
| **2026-07-24** | IOCs extracted. Stage-2 payload **not** retrieved — out-of-scope for this static pass; C2 never contacted from the analysis host. |
| **⚠️ TODO** | Abuse report submitted to GitLab. |
| **⚠️ TODO** | Abuse report submitted to `tiiny.site`. |
| **⚠️ TODO** | Coordinated disclosure to any impersonated party, per `DISCLOSURE.md`. |
| **⚠️ TODO** | Public release of report; root README status updated to `Disclosed`. |

## Communication style observations

> ⚠️ **TODO** — complete from the message thread. Prompts below, following the April 2026 case format; delete any that do not apply.

- English fluency and whether second-language patterns are present
- Response cadence and active hours (a consistent window inconsistent with the actor's stated location is a signal)
- Whether a video or audio call was ever proposed, and whether one occurred
- Whether the company was named directly, or only implied through product description
- Whether the stated product matches the named company's actual product
- Whether the actor pushed back, adapted, or repeated the script after the target identified as security-aware
- Whether urgency was applied to the assessment ("30 minutes", "by tomorrow") to discourage review
- Whether the actor followed up after the repository went unexecuted

## Analyst notes

- The target's own triage caught this before execution. The trigger signals were: a full-stack application delivered as a single commit, and a deprecated dependency (`request`) declared but never imported. Both are visible from `package.json` and a commit log alone, without reading application code.
- No malicious `npm` lifecycle hook exists in this sample. A reviewer whose triage stops at `package.json` scripts would have concluded the repository was safe and then compromised the host with `npm start`.
