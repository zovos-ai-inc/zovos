# Zovos

Public issue tracker and changelog for the **Zovos platform** — compliance and
governance software for community banks and credit unions.

This repository contains **no product source code**. It exists so that bugs,
feature requests, and release notes for `app.zovos.ai` are tracked somewhere
customers can see and search.

- **Bugs and feature requests:** [open an issue](https://github.com/zovos-ai-inc/zovos/issues)
- **Security vulnerabilities:** **never** here — see [SECURITY.md](SECURITY.md)
- **Account, billing, and support questions:** support@zovos.ai

## How reports get here

There are two routes into this tracker.

### 1. In-app "Report a bug"

Signed-in users can report a bug from inside the platform. That report is filed
here automatically as a **pointer issue**: a skeleton with a safe title, the
product area, the app version, and a report id of the form `BR-xxxxxx`.

**Pointer issues deliberately contain none of your text.** Zovos is used by
regulated financial institutions, and a description typed in the app may contain
customer names, account data, or other non-public personal information. That
content is never copied into a public repository. It stays in first-party
support systems, keyed to the `BR-` id.

Pointer issues are labelled `user-reported`. A Zovos engineer enriches them at
triage with a sanitised reproduction once one exists, and closes them with a
note when the fix ships. If we need something from you, we will ask through
support — not by asking you to paste details into the public issue.

Referencing your `BR-` id when you email support@zovos.ai is the fastest way to
connect a public issue back to your full report.

### 2. Filing directly on GitHub

If you have a GitHub account and want to file something yourself, use the issue
forms:

- **Bug report** — something in the platform is broken or behaves incorrectly.
- **Feature request** — something the platform should do and doesn't.

Blank issues are disabled; please use a form so reports stay searchable.

## Before you file

- **Search existing issues first.** Duplicates get closed and linked to the
  original, which is slower for everyone.
- **Include no sensitive information.** This repository is public and its
  contents are indexed by search engines. Do not post customer names, account or
  loan numbers, examination material, screenshots of live tenant data,
  credentials, API keys, tokens, or session identifiers. If a reproduction
  requires any of that, email support@zovos.ai instead and we will take it
  privately.
- **Do not report vulnerabilities here.** See [SECURITY.md](SECURITY.md).

We may edit or delete issue content that exposes sensitive data, without notice.

## Support routes

| What you need | Where to go |
| --- | --- |
| Bug in the platform | In-app **Report a bug**, or a [bug report](https://github.com/zovos-ai-inc/zovos/issues/new?template=bug_report.yml) here |
| Feature request | [Feature request](https://github.com/zovos-ai-inc/zovos/issues/new?template=feature_request.yml) here |
| Account, billing, onboarding, urgent production problems | support@zovos.ai |
| Security vulnerability | security@zovos.ai ([SECURITY.md](SECURITY.md)) |
| Product information | [zovos.ai](https://zovos.ai) |

An issue here is not a support ticket and carries no response-time commitment.
Anything urgent or contractual should go to support@zovos.ai.

## Labels

- `user-reported` — filed from the in-app reporter (a `BR-` pointer issue)
- `bug`, `enhancement` — what kind of report it is
- `area:*` — which part of the platform: `risk`, `policies`, `drafts`, `audit`,
  `integrations`, `auth`, `ui`
- `needs-info` — we need more from the reporter before we can act
- `duplicate` — closed in favour of an existing issue

## Changelog

Platform releases are published as
[GitHub Releases](https://github.com/zovos-ai-inc/zovos/releases) on this
repository.
