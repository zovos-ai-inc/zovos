# Security Policy

Zovos builds compliance software for community banks and credit unions. Security is
the product, so we want to hear about weaknesses quickly and fix them in the open.

## Do not report vulnerabilities in public issues

This repository is a **public** issue tracker. Never file a suspected
vulnerability, exploit, or proof-of-concept as a GitHub issue here — that
discloses it to everyone, including attackers, before we can fix it.

Email **security@zovos.ai** instead. If you have already opened a public issue,
email us and we will remove it.

## Reporting a vulnerability

Email **security@zovos.ai** with:

- a description of the issue and its impact,
- the steps, request/response, or proof-of-concept needed to reproduce it,
- the affected surface (`app.zovos.ai` platform, `admin.zovos.ai` console, the marketing
  site `zovos.ai`, or one of our repositories), and
- how we can credit you, if you'd like credit.

The same channel is published, machine-readably, at
`https://app.zovos.ai/.well-known/security.txt` (RFC 9116).

We do not yet publish a PGP key. If you need to send us something sensitive before we do,
email us and we will arrange an encrypted channel.

## Our commitment

- **Acknowledgement** within **3 business days**.
- **Triage and a severity assessment** within **10 business days**, with an expected
  remediation timeline.
- **Progress updates** at least every 10 business days until resolution.
- **Coordinated disclosure**: we will agree a disclosure date with you and are happy to
  credit reporters who want it.

We are a small team; these are targets we intend to keep, not a contractual SLA.

## Scope

In scope:

- `app.zovos.ai` — the multi-tenant platform (API + web app)
- `admin.zovos.ai` — the tenant-lifecycle admin console (tailnet-restricted)
- `zovos.ai` — the marketing site
- this repository and our other public repositories

Out of scope / please do not:

- run automated scanners that generate significant load, or any denial-of-service test,
- access, modify, or exfiltrate data that is not your own test-tenant data,
- perform social engineering, phishing, or physical attacks against Zovos staff or
  infrastructure,
- test third-party services we depend on (AWS, WorkOS, Anthropic/Bedrock, Tailscale,
  GitHub) — report those to the respective vendor.

## Safe harbour

If you make a good-faith effort to comply with this policy during your research, we will
consider your research authorised, will not pursue or support legal action against you,
and will work with you to understand and resolve the issue quickly. If a third party
brings legal action against you for activity that complied with this policy, we will make
this authorisation known.

We do not currently run a paid bug-bounty program.
