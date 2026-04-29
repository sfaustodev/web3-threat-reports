# Disclosure Policy

This repository follows a coordinated disclosure model. The goal is to maximize defensive value to the community while minimizing harm to legitimate parties whose brands or developers are caught in attacker tradecraft.

## Process

1. **Private notification first.** Any organization whose brand is impersonated, whose developers are targeted, or whose infrastructure is abused is contacted privately before any public release. Contact is made through publicly listed corporate channels (CEO, security team, abuse contacts).

2. **Response window.** A minimum of 24 hours, typically 48–72, is allowed for the affected party to:
   - Confirm receipt
   - Issue their own advisory if they choose
   - Initiate takedowns or report fake profiles from corporate accounts
   - Verify no real employee has been involved
   The window may be extended for complex cases or during weekends/holidays.

3. **Infrastructure takedown.** Hosting providers and platforms supporting attacker infrastructure are notified in parallel via their published abuse channels (Vercel `abuse@vercel.com`, Atlassian/Bitbucket abuse forms, LinkedIn Trust & Safety, GitHub abuse, etc.).

4. **Public release.** After the disclosure window, the report is published in this repository and may be linked from professional social channels (LinkedIn, X). Personal information of the *targeted developer* (i.e., me) is included by choice; attacker-controlled identifiers (handles, domains, tokens, repo URLs) are published in full.

## What is NOT redacted

- Attacker handles (LinkedIn, GitHub, Bitbucket, email addresses appearing in commits)
- Attacker-controlled domains, URLs, tokens, and infrastructure
- Repository names and contents under attacker control
- Documented TTPs and code snippets from malicious repos (for defender pattern-matching)

## What IS redacted

- Personal information of any third-party victim contacted by the attacker (when known)
- Sensitive operational details from affected organizations not relevant to community defense
- Contact details of affected company employees beyond public-facing executives

## Stage-2 payloads

Second-stage payloads from attacker C2 are **not retrieved through the workflow used to produce these reports**. Retrieval requires properly contained sandboxes (Any.run, REMnux + INetSim, air-gapped VM with mitmproxy) and is documented as out-of-scope unless an authorized SOC handles it. When stage-2 analysis becomes available through partners, it is added as an appendix with attribution.

## Conflicts of interest

When a report intersects with a current or potential client engagement, that fact is disclosed at the top of the report. Reports are not used as leverage against companies — the disclosure precedes any business conversation.

## Contact

Vulnerability disclosure or coordinated takedown coordination: `sfaustodev@gmail.com`
