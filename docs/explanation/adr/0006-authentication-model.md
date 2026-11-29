# ADR 0006: GitHub OAuth in the Worker with a signed session cookie

- Status: Accepted
- Date: 2026-11-29

## Context

TomeTrove is multi-user: anyone should be able to sign in without the author provisioning an account. The [privacy policy](https://github.com/Zolletta/TomeTrove/blob/main/PRIVACY.md) promises that no email address and no personal profile data reach TomeTrove. Some pages must stay public (the homepage, the legal pages and shared lists, [ADR 0015](0015-public-wish-list-sharing.md)), and the sign-in flow must be testable locally with `wrangler dev`. Authentication is chosen early because every route depends on it.

## Options

1. **Cloudflare Access with GitHub as identity provider.** Rejected: Access has no self-service sign-up, since a policy must allow each user; it reads the user's email; public pages need bypass rules; the free Zero Trust plan has a seat limit; and the flow cannot run under `wrangler dev`.
2. **A self-hosted identity provider (Keycloak, Authentik, Zitadel).** Rejected: a second application and database to run and update for a learning project.
3. **A hosted auth service (Clerk, Auth0, WorkOS).** Rejected: an external dependency with pricing at scale, and it stores profile data.
4. **Custom accounts with passwords.** Rejected: password storage, resets and email verification are where security mistakes happen, and they need an email address.
5. **Bearer tokens for API clients.** Rejected: the only client is TomeTrove's own pages, and a cookie needs no token handling in JavaScript.
6. **GitHub OAuth handled by the Worker, with a signed session cookie.** Chosen.

## Decision

The Worker runs the GitHub OAuth flow itself with the minimal `read:user` scope. After the callback it keeps only the numeric GitHub user ID, finds or creates the matching user row, and issues a signed, short-lived session token in an HTTP-only cookie. Every authenticated request is verified from that cookie alone; there is no Bearer header and no development login shortcut.

GitHub stays responsible for passwords, two-factor authentication and account recovery. The routes, cookie attributes, token claims and lifetime are in the [API endpoints reference](../../reference/api-endpoints.md#conventions); setting up the OAuth apps is in [Set up GitHub OAuth](../../how-to/set-up-github-oauth.md).

## Consequences

- **Positive**: self-service sign-up with an account most users already have; no email or profile data stored; public pages need no special configuration; the same flow runs locally with a localhost OAuth app; the token handling is small, testable TypeScript.
- **Negative**: users without a GitHub account must create one; TomeTrove owns the session security (signing secret, cookie flags, CSRF on state-changing requests); two OAuth apps are needed, one for production and one for localhost.
- **Neutral**: another OAuth provider could be added later by mapping its user ID to the same user row, with a new ADR.
