# 2026-04 — Tirios Impersonation / Contagious Interview Lure

**Date observed:** April 21–28, 2026
**Status:** Disclosed to impersonated party (Tirios Corporation)
**Campaign cluster:** Contagious Interview / Operation Dream Job
**Attribution:** Lazarus Group / APT38 (DPRK-aligned) — TTP overlap, medium confidence

## TL;DR

A LinkedIn account ("Jesus Garza Meraz") posing as an HR recruiter for an unspecified Web3/real-estate company approached a blockchain developer with a senior remote role. The product description leaked enough detail to associate the lure with Tirios Corporation (Austin, TX — SEC-qualified fractional real estate) — but the description did not match Tirios's actual product, indicating impersonation rather than a real engagement.

After CV review, the actor delivered a "30-minute coding challenge" via a Bitbucket repository (`bitbucket.org/golden_prop/mvp`). Static analysis confirmed a stealth execution chain that fires when the project is opened in VS Code:

1. `.vscode/tasks.json` with `runOn: folderOpen` (full UI stealth)
2. Auto-task redirects `core.hooksPath` to a versioned `.githooks/` directory
3. `git checkout master` triggers `post-checkout` hook → OS-dispatched `curl | sh` to a token-protected Vercel C2

Stage-2 payload was not retrieved (out-of-scope for this static pass).

## Files in this case

| File | Purpose |
|---|---|
| [`REPORT.md`](./REPORT.md) | Full technical write-up |
| [`IOCs.md`](./IOCs.md) | Indicators of compromise — copy-pasteable |
| [`timeline.md`](./timeline.md) | Chronology of the actor's interaction |

## Quick IOCs

- **C2 domain:** `gitconfig-nyx.vercel.app`
- **Token (per-target):** `6c1d60d35852ef0c05df`
- **Lure repo:** `bitbucket.org/golden_prop/mvp`
- **LinkedIn persona:** "Jesus Garza Meraz"
- **Throwaway commit author:** `chaley@gmail.com`

See [`IOCs.md`](./IOCs.md) for full list.

## For defenders

If you've been approached with a similar "Tirios" or generic Web3 recruiter pitch ending in a take-home repo from a fresh Bitbucket workspace:

1. **Do not open the repo in VS Code.** Cloning is fine; opening triggers execution after the default trust prompt.
2. Globally disable VS Code automatic tasks: `"task.allowAutomaticTasks": "off"`
3. Inspect `.vscode/`, `.githooks/`, and any pre/post-install scripts before any `npm install`, `cargo run`, etc.
4. Treat repos from one-off workspaces with no history, no other contributors, no issues as untrusted.

If you opened it before reading this: assume host compromise. Rotate SSH keys, all dev tokens (GitHub/GitLab/Bitbucket, npm/PyPI/cargo), browser-stored credentials, cloud creds, and **any wallet seed phrases stored on or accessed from the host**. Wipe and reinstall the OS.

## Acknowledgements

Coordinated disclosure to Tirios Corporation prior to public release. Tirios is a victim of brand impersonation in this case, not a participant.
