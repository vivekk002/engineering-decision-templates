# Engineering Decision Templates

Free, copy-paste Markdown and CSV templates to help software teams capture consequential engineering decisions, rejected alternatives, and the context behind pull requests—without bloating your wiki.

## What's Included

- `adr-template.md` — Single-decision Architecture Decision Record (ADR) template
- `engineering-decision-log.md` — Scannable multi-decision Markdown index table
- `engineering-decision-log.csv` — Spreadsheet-ready decision log (Excel / Sheets)
- `.github/pull_request_template.md` — Compact decision-context block for PR reviews

## Full Guides & Worked Examples

- [ADR Template & Session Auth Supersession Examples](https://meldora.site/guides/architecture-decision-record-template)
- [Engineering Decision Log Table (Markdown & CSV + API/Webhook Examples)](https://meldora.site/templates/decision-log)
- [Linking Engineering Decisions to Pull Requests (Redis Caching Example)](https://meldora.site/guides/link-decisions-to-pull-requests)

## When to Record a Decision

Skip routine refactors and minor dependency bumps. Write a record when a choice is expensive or slow to reverse, spans multiple services or API contracts, introduces a new dependency or operational constraint, or is likely to spark debate again during future code reviews.

## Quick Start

Copy `adr-template.md` into `docs/adr/` for deep system design choices. Track high-level product, API, and infra choices in `engineering-decision-log.md`. Add the PR template snippet so reviewers see trade-offs in each meaningful PR. When a choice changes, never overwrite history—add a new record and mark the old one "Superseded" pointing to its replacement.

## Optional Tooling

Want Draft / Decided / Superseded statuses, review-date reminders, revision history, and linked tasks/docs alongside optional read-only GitHub PR links? These Markdown files can be imported (up to 25 records per batch) into [Meldora](https://meldora.site).

## License

MIT — adapt freely for your team's repository or internal wiki.
