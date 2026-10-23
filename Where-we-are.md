# Where we are

Last updated 2026-10-23.

## On the way to main

The first large pull request is open and green: the module runtime, sign-in monitoring, the People view, notifications with service health and Message center, the first five audits with domain scope and CSV export, and the recorded demo. It merges once reviewed. One small follow-up is ready: copying an account's email in one click, one at a time or the whole list.

## Built and tested on the work branch

| Area | What it adds |
|---|---|
| Permission packs enforced | A feature runs only when its own read pack is enabled, even when packs share a Microsoft permission |
| Conditional Access audit | Every policy in plain words; flags a missing legacy-authentication block, missing MFA for administrators, and users excluded from MFA |
| Risky users audit | Identity Protection's risky users, scoped by domain (needs Entra ID P2) |
| Managed devices audit | Intune devices, compliance, stale check-ins, encryption, jailbroken phones |
| App consents audit | Enterprise apps, the permissions they hold, unverified publishers, high-risk permissions |
| Microsoft 365 app usage audit | Who has used Outlook, Word, Excel, PowerPoint, OneNote and Teams in 90 days |

## Built, in adversarial review

Each of these went through at least one hostile review pass. The findings are being fixed and each slice is reviewed again before it merges.

| Area | What it adds | Review state |
|---|---|---|
| Directory change feed | Every directory audit event kept for years (Microsoft keeps 7 or 30 days), a filterable feed, changes on each person's page, findings for risky changes | Fixing a stall on persistent Microsoft errors |
| Audit trends and schedules | Each audit's numbers over time; audits that run daily or weekly | Fixing one permission-widening case |
| Setup script and checklist | `npm run setup` registers the app, makes the certificate and writes `.env`; a first-run checklist | Simplifying how it picks which registration to update |
| Handoffs and receipts | Export an audit's list for an action tool, import what it reports back, show it on each person's page | Fixing a cleanup race |

## Being built

| Area | What it adds |
|---|---|
| Usage report reader | Reads Microsoft's per-user usage reports (mail, Teams, OneDrive, SharePoint, mailbox size) |
| Account activity audit | One row per account: sign-ins, workload activity, licences direct or through groups, group memberships, and a verdict such as "quiet everywhere" or "quiet, but others use their files" |
| This week | One page for the last seven days: new findings, accounts gone quiet, audit drift, directory changes, Microsoft deadlines |
