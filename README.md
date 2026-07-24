# web3-threat-reports

Threat intelligence reports on social engineering, supply-chain, and recruiting-lure attacks targeting Web3 / blockchain developers and the wider crypto industry.

Maintained by **Juan Fausto** — Blockchain Security Researcher. Background: ex-Binance, 300+ smart contract audits across EVM and non-EVM chains.

📧 sfaustodev@gmail.com · 🔗 [github.com/sfaustodev](https://github.com/sfaustodev) · 🔗 [linkedin.com/in/juan-fausto-07](https://www.linkedin.com/in/juan-fausto-07)

---

## What's here

Each folder under this repository documents a single incident or campaign observation, including:

- **REPORT.md** — full technical write-up (executive summary, vector analysis, attribution, recommendations)
- **IOCs.md** — extracted indicators of compromise in shareable form
- **timeline.md** — chronology of the actor's interaction with the target
- **README.md** — short case summary

All analysis is **static-only** unless explicitly noted. No payloads are retrieved or executed inside this repository's workflow.

---

## Reports

| Date | Case | Campaign | Status |
|---|---|---|---|
| 2026-04 | [`tirios-contagious-interview`](./2026-04-tirios-contagious-interview/) | Contagious Interview / Operation Dream Job (Lazarus / APT38) | Disclosed |
| 2026-07 | [`tiri-group-contagious-interview`](./2026-07-tiri-group-contagious-interview/) | Contagious Interview / Operation Dream Job (Lazarus / APT38) | In progress |

---

## Disclosure policy

Reports here follow a **coordinated disclosure** approach:

1. The impersonated party (or other affected entity) is contacted privately first
2. A reasonable response window is given before public release (typically 24–72 hours, longer when active mitigation is needed)
3. Hosting providers and infrastructure operators (Vercel, Bitbucket, GitHub, etc.) are notified for takedown via their abuse channels
4. Only after the above does the report go public, with personal information of the targeted developer redacted where appropriate

See [`DISCLOSURE.md`](./DISCLOSURE.md) for the full policy.

---

## Why this exists

Crypto-targeted social engineering is now the dominant vector for losses in the Web3 ecosystem — far outpacing smart contract bugs by USD volume. The defensive literature is fragmented, mostly behind vendor paywalls or buried in private SOC bulletins. This repository is a public, citable, attacker-realistic record of the campaigns I encounter in the wild, written in the language defenders actually need: clear vectors, copy-pasteable IOCs, and concrete mitigations.

If a campaign here matches one you're tracking, or if you have additional infrastructure pivots, please reach out — credited collaboration welcome.

---

## License

Reports and written content: [CC BY 4.0](./LICENSE) — share, adapt, cite freely with attribution.

Snippets of attacker-controlled code reproduced here are the threat actor's; their inclusion is for defensive analysis purposes only.
