# Timeline — `tiri-group` GitLab Assignment Lure

All times approximate, in target's local timezone (BRT, UTC−3) unless noted.

> Social-engineering rows completed 2026-07-24 from the LinkedIn message thread. Disclosure workflow completed 2026-07-24.

| Date / Time | Event |
|---|---|
| **2026-07-15** | Initial contact via LinkedIn DM from persona `vimelyn fuentes` ("Vimelyn Fuentes"). Pitch: "innovative hotel/accommodation booking web application", "strong compensation and interesting technical challenges". No company named. Target replied 19:29 expressing interest. |
| **2026-07-20 05:15–05:17** | `Job Description.pdf` (73 KB) delivered — names no company. CV requested. |
| **2026-07-21 19:13** | CV submitted (`Juan_Fausto_AI_Engineer.pdf` variant). |
| **2026-07-21 20:26–21:51** | Salary expectation requested; target quoted "1.5k USDT more or less". |
| **2026-07-22 05:16–05:18** | Figure accepted with a bare "okay" — no negotiation. Hiring process outlined: "test assignment → tech and final interview → offer". Assessment announced as "a simple Rust test" plus a promised call with "our project manager"; actor asks "When can you start the test?". |
| **2026-07-23 09:37–15:16** | Scheduling exchange; no hard deadline imposed — actor lets target pick the start time. |
| **2026-07-23 20:41** | Assignment delivered: Notion page "Rust Skill Test" (`hxxps://app.notion[.]com/p/Rust-Skill-Test-38fc5eb718a58000bc3ee60dd711f408`) containing the GitLab clone URLs for `gitlab.com/tiri-group/assignment` (SSH and HTTPS). Delivered artifact is a JavaScript project — no Rust. |
| **2026-07-24** | Target flagged the repository as suspicious **before executing anything**. Initial triage of `backend/package.json` noted the deprecated unused `request` dependency and a project scale inconsistent with the stated commit count. |
| **2026-07-24** | **Static analysis performed** in an isolated container. Shallow clone (`--depth 1`); no `npm install`, no `node`, no lifecycle scripts executed. |
| **2026-07-24** | Dropper identified at `backend/src/utils/apiErrorHandler.js`. C2 URL recovered from the embedded base64 literal. |
| **2026-07-24** | Trigger chain traced: `routes/v1.js` → `department-module.js` module-scope `initializeHandler()` → failing request → `catch` → dropper. Compromise confirmed to require only `npm start`. |
| **2026-07-24** | IOCs extracted. Stage-2 payload **not** retrieved — out-of-scope for this static pass; C2 never contacted from the analysis host. |
| **2026-07-24** | Abuse reports submitted in parallel, per `DISCLOSURE.md` §3: GitLab (`tiri-group` group / `assignment` repo), `tiiny.site` (`chocolate-keri-49` deployment), LinkedIn Trust & Safety (`vimelyn fuentes` profile), and Notion ("Rust Skill Test" page). |
| **2026-07-24** | Private-notification step (`DISCLOSURE.md` §1–2) not applicable: no company is named or impersonated anywhere in the thread, the job description, or the lure repository. |
| **2026-07-24** | Public release. Root README status set to `Disclosed`. |

## Communication style observations

- **English:** functional but terse, with second-language patterns — article omission ("This is job description.", "This is test assignment."), stray punctuation (",." / "/" for "?"), formulaic transitions. No idiomatic register.
- **Active hours (BRT, UTC−3):** actor messages cluster at 05:15–05:18 and 09:37 in the early morning, and 20:26–20:41 in the evening. The early-morning window corresponds to mid-afternoon/evening in UTC+8/+9 timezones; recorded as an observation, not an attribution claim.
- **Calls:** a call with "our project manager" was promised but never proposed concretely and never occurred. No video or audio interaction at any point — identity never verifiable.
- **Company:** never named directly; implied only through product description ("hotel/accommodation booking web application"). The attached job description also names none, so product-vs-company consistency cannot be checked — itself the signal.
- **Urgency:** mild. No hard time limit; the actor let the target pick the start time. Pressure came from framing instead — "simple Rust test" minimizes review expectation, and the assignment gates every further process step.
- **Script adherence:** message flow is rigidly sequential (pitch → JD → CV → salary → process → assignment), with minimal reaction to the target's answers; the instant "okay" to a crypto salary figure is characteristic of script over negotiation.
- **Follow-up:** none observed as of 2026-07-24, with the repository unexecuted.

## Analyst notes

- The target's own triage caught this before execution. The trigger signals were: a full-stack application delivered as a single commit, and a deprecated dependency (`request`) declared but never imported. Both are visible from `package.json` and a commit log alone, without reading application code.
- No malicious `npm` lifecycle hook exists in this sample. A reviewer whose triage stops at `package.json` scripts would have concluded the repository was safe and then compromised the host with `npm start`.
