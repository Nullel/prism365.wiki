# Features

## Sign-in monitoring

Collects every interactive sign-in from Microsoft Graph, learns where and on which devices each account normally signs in, and flags what breaks that: impossible travel, password sprays, repeated MFA prompts, a success right after a run of failures. Collection resumes on its own after a restart and records any gap it could not read. Accounts marked as canaries (decoys nobody should use) turn any sign-in attempt, successful or not, into a critical finding.

## People

One page per account: where they signed in from, full addresses and devices, the apps they use, their manager and licences from the live directory, open findings and every stored sign-in. Emails copy in one click.

## Audits

Checks run when you need them, kept, filterable, sortable and exportable as CSV:

- Inactive accounts by days since the last successful sign-in
- Licences to reclaim
- MFA registration
- Guest accounts
- Licence capacity
- Conditional Access policies
- Risky users
- Privileged roles, active and eligible
- Passwords: age, expiry and accounts set never to expire
- Managed devices
- App consents
- Groups and Teams: no owners, only disabled owners, inactive teams
- Mailbox storage
- Microsoft 365 app usage
- Account activity

Account audits can be limited to chosen domains. What a limited result leaves out is still flagged when it matters, such as administrators without MFA outside the scope.

## Alerts

Rules for what you want to hear about without opening Prism365: new findings at a severity, an audit number crossing a threshold or moving, a directory change, collection stopping. They go out through your own mail relay or an HTTPS webhook (Teams, Slack or your own endpoint), never through Microsoft. Audit results can go out as CSV on a schedule, and the This week summary every Monday.

## Service health and notifications

Microsoft's incidents and advisories for the services the tenant uses, and Message center posts with deadlines, retirements and major changes, each change tracked as a revision.

## Demo

The demo replays real responses recorded from the server running against an invented company, so every screen can be tried without a tenant.
