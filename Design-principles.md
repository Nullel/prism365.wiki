# Design principles

## Read only, always

The Graph client refuses every request that is not a read, and every endpoint belongs to one declared permission pack. The single exception being built is the download of Microsoft's usage reports, which follows one redirect to Microsoft's report host without sending the token.

## Packs, not just permissions

Microsoft grants permissions; several features share one. Prism365 enforces the pack itself, so turning on the directory change feed never switches on sign-in collection, even though both use `AuditLog.Read.All`.

## Your own sign-in

Collection, audits and schedules run on a signed-in administrator's delegated session. A schedule never reads more than the administrator who set it could read.

## Every read is recorded

Each person-triggered read writes an access-ledger entry first, with ids and counts only.

## Nothing lost silently

Collectors never move past data they did not read. What Microsoft would not return becomes a finding instead of a hole.

## Reviewed adversarially

Anything that stores data, handles credentials or changes the read boundary goes through hostile review passes. Findings are reproduced with scripts before they are fixed, and each fix gets a test that fails without it.
