# Project Resolution (paivot vault)

A session's project is the work it advances, not the folder it started in. PoC and customer work often starts in a shared repo such as `sedemo-platform`, so paivot's `[VAULT] Project: <repo>` line is only a hint.

- On the first substantive prompt, infer the project (customer or PoC names, existing `~/Claude/projects/*.md` notes) and confirm it in one line before using it. If nothing points away from the repo, the repo is the project.
- Read context from, capture into, and name the session after the resolved project. At session end, update that note's `status`, `next` and `updated_at`.
- Full convention: `vlt vault="Claude" read file="Project Resolution"`.

## Customer and PoC project notes: write straight to `projects/`

"Let's start prepping for <customer>" or "start a PoC doc for <customer>" means: create `~/Claude/projects/<slug>.md` directly. Never stage it in `_inbox/` or run `/vault-triage` for it.

- The paivot `pvg guard` blocks Write/Edit and shell writes into `projects/`, but allows a **bare `vlt` call**: one command, no unquoted `; | < > &`, backticks or `$(`. Newlines inside single quotes are fine. So create with one call, body inline in single quotes (no `'` in the body):
  `vlt vault="Claude" create name="<slug>" path="projects/<slug>.md" content='---…---\n# …'`
- Update with bare `vlt vault="Claude" property:set`, `append`, or `patch file="<slug>" old="…" new="…"`. Never wrap `vlt` in `for`, `cd &&`, pipes or `$(<file)`; that trips the guard. One note per call.
- Frontmatter follows [[Project Note Schema]] (`vlt vault="Claude" read file="Project Note Schema"`); the `~/notes/Projects.base` reads `projects/` via the `~/notes/projects` symlink. For customer work: `type: project`, `status: active`, `area: akuity-poc` (the Akuity PoCs view filters on it), non-empty `next`, `domain: customer-deal`. Slug must not end in `-memory`. Keep `: ` and ` #` out of unquoted values (e.g. `next`): broken YAML silently drops the note from the base.
- End the body with `## Related` (at least `[[akuity-platform]]`) and `## Tags` (`#customer-deal …`) so the note is never an orphan.

## Every customer/PoC note links its HubSpot deal (SOP)

When starting or prepping customer/PoC work, look up the company's deals in HubSpot (company by domain, then associated deals) and record on the note, each with its own bare `vlt property:set`:

- `hubspot_deal`: URL of the **open** deal, `https://app.hubspot.com/contacts/21537535/record/0-3/<dealId>` (no utm params). Closed-lost or closed-won deals don't count; for an existing customer, an open renewal/expansion deal does.
- `ae`: the deal owner's name (`search_owners` on `hubspot_owner_id`); if there's no deal, the AE from the calendar invite or Slack.
- `deal`: one-line summary, `<deal name>, <amount>, close <date> (HubSpot <today>)`. Keep `: ` and ` #` out of it.

**No open deal:** leave `hubspot_deal` unset, set `deal: MISSING - no open HubSpot deal. <what was checked, date>`, and flag it to the user in the prep summary, naming the AE to follow up with. Ada handles all messaging: never send or draft Slack, email or other messages for this. The note then shows in the "Missing HubSpot deal" view of `~/notes/Projects.base` until `hubspot_deal` is filled in. Re-check HubSpot whenever the note is touched again and clear the flag once the deal exists.
