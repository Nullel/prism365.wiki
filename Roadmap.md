# Roadmap

Prism365 grows in the order that gives the most visibility for the least new permission. Every feature reads only, and every new permission is requested once, for a named feature.

## Now

1. Finish the review fixes for the change feed, trends and schedules, setup, and handoffs, then merge them.
2. Finish the usage report reader and the Account activity audit.
3. Build the This week page on top of the change feed and trends.
4. Re-record the demo with every new screen and publish it.

## Next

- One consent request for the optional packs: Conditional Access, risky users, devices, app consents and usage reports. Each audit says exactly what it needs until then.
- Name concealment in usage reports: Microsoft hides names by default, and a Global Administrator turns it off once so per-person activity can be shown.
- A network install option (`--host`) so a team can reach one Prism365 on an internal address, with a proper certificate.

## Later

- An application identity for around-the-clock collection without a signed-in administrator. This is also what makes mail forwarding visible: inbox rules that forward mail can only be read for every mailbox with an application permission. It gets its own threat model first (see ADR-0009).
- More change sources: Conditional Access and app changes are already in the directory feed; Exchange mail-flow changes need a source that keeps Prism365 read-only.
- Retention controls in the interface for each kind of stored data.

## Not planned

- Any write to the tenant. Offboarding, licence removal and similar actions belong to the action tool. Prism365 gives it the list and shows what it reports back.
- Mailbox delegates and admin-set forwarding through Exchange. Reading them needs a write-capable Exchange role, so the action tool collects them before it acts and reports them in its receipt.
