# ADR 0013: In-app alerts only

- Status: Accepted
- Date: 2026-11-29

## Context

When a monitored price drops below the user's threshold, the user should find out. Common delivery channels are in-app notifications, email and webhooks. TomeTrove never receives or stores an email address ([ADR 0006](0006-authentication-model.md) and the [privacy policy](https://github.com/Zolletta/TomeTrove/blob/main/PRIVACY.md)).

## Options

1. **In-app notifications only.** Chosen.
2. **Email.** Rejected: TomeTrove has no email address to send to, and collecting one would break the privacy policy.
3. **Webhooks to a user-configured URL (Discord, Telegram, Slack).** Rejected: a user-supplied outbound URL needs validation, secrets and abuse protection, for a small audience.
4. **Several channels chosen by the user.** Rejected: it includes the problems of options 2 and 3.

## Decision

Alerts are in-app only. The price-fetching consumers ([ADR 0012](0012-scheduled-price-fetching.md)) write one alert row per event, and the UI shows unread alerts when the user visits. There is no email and no webhook delivery, and the data model carries no columns for them. The alert table is defined in the [data model reference](../../reference/data-model.md).

## Consequences

- **Positive**: no email infrastructure and no personal data; no outbound calls to user-controlled URLs; the simplest thing to build and test.
- **Negative**: users only see a drop when they open TomeTrove, so a short-lived discount can be missed.
- **Neutral**: an external channel would need its own ADR and a privacy-policy change.
