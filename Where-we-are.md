# Where we are

Last updated 2026-11-07.

## On main

Everything below is merged, tested (more than 2,300 automated tests, including PostgreSQL 17 suites in CI) and in the demo. The newest pieces have not yet run against a live tenant.

| Area | What it does |
|---|---|
| Sign-in monitoring | Collects every sign-in, learns each account's usual places and devices, flags what breaks them |
| Canary accounts | Decoy accounts an administrator marks; any sign-in attempt on one is a critical finding |
| People | One page per account: places, devices, apps, licences, findings, directory changes, actions reported by other tools, and an Access tab with groups and roles, what they own, the Conditional Access policies that reach or exclude them, and what each audit found |
| Shared mailbox access | Full Access, Send As and Send on Behalf from a read-only Exchange export the administrator runs and imports; Prism365 never holds an Exchange credential |
| Directory change feed | Every directory change kept for ten years by default, searchable, with findings for risky changes |
| Combined risks | Joins the latest audits per person and flags the dangerous combinations: administrators without MFA, at-risk accounts without MFA, dormant administrators, guests with roles, admins on weak devices, disabled accounts still holding access, licences paid for unused accounts; shown on Overview and on each person's page |
| Full review | One button, or a weekly schedule, runs every audit in a safe order within Microsoft's limits and finishes with Combined risks |
| Audits | Sixteen audits, grouped by family, with Account activity as the lifecycle hub: inactive accounts, licences to reclaim, MFA registration, guests, licence capacity, Conditional Access, risky users, privileged roles, passwords, managed devices, app consents, groups and Teams, mailbox storage, Microsoft 365 app usage, account activity |
| Trends and schedules | Each audit's numbers over time; audits that run daily or weekly on their own |
| This week | One page for the last seven days, built from stored data |
| Alerts | Rules for findings, audit numbers, directory changes and collection gaps, sent by email through your own relay or by webhook (Teams, Slack or your own), never through Microsoft; scheduled CSV exports and a weekly summary |
| Handoffs | Export an audit's list for an action tool; import the receipt it sends back |
| Setup | `npm run setup` registers the app and certificate and writes `.env`; a first-run checklist |
| Notifications | Microsoft service health and Message center, tracked as revisions |

## Needs the tenant, not code

The newer audits read with permissions a Global Administrator consents to once: `Policy.Read.All`, `IdentityRiskyUser.Read.All` (Entra ID P2), `DeviceManagementManagedDevices.Read.All`, `Application.Read.All`, `Reports.Read.All`, `RoleManagement.Read.Directory`, `Group.Read.All` and `Domain.Read.All`. Per-person usage also needs the Reports Reader role and Microsoft's report name concealment turned off. Eligible and time-bound roles need Entra ID P2 or ID Governance.
