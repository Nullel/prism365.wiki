# Where we are

Last updated 2026-10-24.

## On main

Everything below is merged, tested (more than 1,300 automated tests, including PostgreSQL 17 suites in CI) and running on the maintainer's own tenant.

| Area | What it does |
|---|---|
| Sign-in monitoring | Collects every sign-in, learns each account's usual places and devices, flags what breaks them |
| People | One page per account: places, devices, apps, licences, findings, directory changes, actions reported by other tools |
| Directory change feed | Every directory change kept for ten years by default, searchable, with findings for risky changes |
| Audits | Eleven audits: inactive accounts, licences to reclaim, MFA registration, guests, licence capacity, Conditional Access, risky users, managed devices, app consents, Microsoft 365 app usage, account activity |
| Trends and schedules | Each audit's numbers over time; audits that run daily or weekly on their own |
| Handoffs | Export an audit's list for an action tool; import the receipt it sends back |
| Setup | `npm run setup` registers the app and certificate and writes `.env`; a first-run checklist |
| Notifications | Microsoft service health and Message center, tracked as revisions |

## In review

| Area | What it adds |
|---|---|
| This week | One page for the last seven days, built from stored data |
| Demo | Re-recorded with every screen above |

## Needs the tenant, not code

The newer audits read with permissions a Global Administrator consents to once: `Policy.Read.All`, `IdentityRiskyUser.Read.All` (Entra ID P2), `DeviceManagementManagedDevices.Read.All`, `Application.Read.All` and `Reports.Read.All`. Per-person usage also needs the Reports Reader role and Microsoft's report name concealment turned off.
