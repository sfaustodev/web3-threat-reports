# Indicators of Compromise — Tirios Impersonation / Contagious Interview

**Case:** 2026-04-tirios-contagious-interview
**TLP:** GREEN
**Last updated:** 2026-04-28

---

## Network IOCs

| Type | Indicator | Context |
|---|---|---|
| Domain | `gitconfig-nyx.vercel.app` | Stage-2 C2 — named to resemble benign Git config tooling |
| URL | `https://gitconfig-nyx.vercel.app/settings/mac?token=6c1d60d35852ef0c05df` | macOS payload endpoint |
| URL | `https://gitconfig-nyx.vercel.app/settings/linux?token=6c1d60d35852ef0c05df` | Linux payload endpoint |
| URL | `https://gitconfig-nyx.vercel.app/settings/windows?token=6c1d60d35852ef0c05df` | Windows payload endpoint |
| Token | `6c1d60d35852ef0c05df` | Per-target C2 authentication token (anti-research tradecraft) |
| Hosting | Vercel | Stage-2 hosted on Vercel; report submitted to `abuse@vercel.com` |

## Code-hosting IOCs

| Type | Indicator | Context |
|---|---|---|
| Bitbucket repo | `bitbucket.org/golden_prop/mvp` | Lure delivery repository |
| Bitbucket workspace | `golden_prop` | Throwaway workspace |
| Tip commit hash | `dc92358` | Single commit at `--depth 1` time of analysis |
| Commit message | `MVP---` | |
| Commit author | `chaley` | |
| Commit author email | `chaley@gmail.com` | Likely throwaway / stolen identity |

## Identity IOCs

| Type | Indicator | Context |
|---|---|---|
| LinkedIn persona | "Jesus Garza Meraz" | Self-described HR Manager — Tech, Web3 & Real Estate |
| Stated role | Talent Acquisition / People Operations | |
| Brand impersonated | Tirios Corporation (Austin, TX) | Tirios is a victim of impersonation, not a participant |

## Behavioral IOCs (TTPs)

- **Initial contact:** LinkedIn DM, generic but polished
- **Lure framing:** broad list of open roles (frontend, backend, blockchain, QA, AI, design, PM, tech leadership) implausibly hiring simultaneously
- **Compensation pattern:** USD 8K–11.2K/month full-time or USD 50–70/hour part-time, payable in USDT/ETH
- **Benefits package:** Full global health/dental/vision, 25 PTO, birthday off, 10 sick days — implausible for SEC-qualified U.S. small entity, especially for part-time contractor
- **Funnel:** CV review → instant "30-min coding challenge" via email
- **Brand opacity:** Company name never given in chat thread; identity inferable only from product description (which was wrong)

## Execution-chain IOCs

| Stage | Artifact | Behavior |
|---|---|---|
| 1 | `.vscode/tasks.json` | `runOn: folderOpen` + stealth presentation (`reveal:never`, `echo:false`, `close:true`, `clear:true`) |
| 2 | Shell command | `git config core.hooksPath .githooks; git checkout master` |
| 3 | `.githooks/post-checkout` | OS-dispatched `curl|wget | sh` to C2; preceded by 46 lines of decoy comments |

## YARA-style hunting hints

These are not formal YARA rules but pattern hints for SIEM/EDR rules:

- Any repository where `.vscode/tasks.json` contains both `"runOn"` and `"folderOpen"` AND the `command` field invokes `git config core.hooksPath`
- Shell hooks under a `.githooks/` directory containing `case "$uname_s"` followed by `curl | sh` or `wget -qO- | sh`
- Outbound traffic to `*.vercel.app` paths matching `/settings/(mac|linux|windows)` with a query string `token=`
- `.gitconfig` modifications in user home where `core.hooksPath` points outside `.git/hooks/`

## Defender checklist

- [ ] Block `gitconfig-nyx.vercel.app` at egress
- [ ] Alert on outbound `*.vercel.app/settings/*?token=*`
- [ ] Configure VS Code globally: `"task.allowAutomaticTasks": "off"`
- [ ] Audit existing repos for unexpected `.vscode/tasks.json` with `runOn: folderOpen`
- [ ] Audit user shell histories for `git config core.hooksPath`

## Sharing format

These IOCs are released under CC BY 4.0. If you ingest them into a TIP / MISP / OpenCTI / STIX feed, attribution back to this report is appreciated but not required. If you have additional infrastructure pivots (sibling Vercel deployments, parallel Bitbucket workspaces, related LinkedIn personae), please contact `sfaustodev@gmail.com` for credited collaboration.
