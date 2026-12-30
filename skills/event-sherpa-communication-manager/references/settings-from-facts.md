# Settings from the facts of the event

Use [deciding facts](deciding-facts.md) only for choices in the requested
scope. These are proposals, never permission to act, send or publish. Keep
the approved Story, locked values, supplied wording, existing decisions and
dependencies. If a proposal would change them, flag the conflict first.

1. Find the cited article in the knowledge index (03.01 means kb.cs.03.01
   or kb.en.03.01). Check the label, available values and effect. If the
   article does not support a setting, keep it open and verify it with
   Product Specialist. Check the current tools separately before any write.
2. Read the brief and the latest approved inputs. Count actual sessions,
   distinct places, overlaps and description lengths where relevant. Missing
   places do not establish that the programme is on one stage.
3. Propose a value in the role's own contract. Record the deciding facts
   and article in the reason or beside the recommendation in the reply.
   Keep the source of a supplied value. Never invent a threshold or field.
4. For a missing fact, give a documented general default only if safe,
   identify it as a default and record the missing fact as an open item.
   Keep decisions about capacity, recipients and access open until confirmed.
5. For **Ask** rows, ask once about the trade-off without recommending
   either option. Skip answered questions. Leave the choice open until
   answered, even when the admin offers a default.

On revision, reassess affected proposals when their inputs change. Explain
each recommendation in plain words with the fact behind it.

## Manual steps

Check what the connected tools support for this event first. Do not turn
missing permission, a pending Story decision or an uncertain write into a
manual workaround. Keep the role's approval and dependency rules.

Record each manual action once in `manual_steps`. Give it a unique `step_id`,
the admin `screen` as the article names it, an `action` in one sentence,
the relevant plan IDs in `refs` and the article ID in `kb_ref` (for example
`kb.cs.02.04`). Point the corresponding blocked operation's `manual_step`
to this ID. For revisions of old plans, convert any earlier free-text
instructions to steps before switching to IDs.

Use `done_by` to distinguish `organizer` (default), `support` and
`customer_success`. If only Happenee can do it, name the responsible team
and what to supply instead of directing the organizer to a restricted screen.

In the reply, say what the tool cannot do, who does it and where. Include
a lead time only when the article specifies one. Explain a missing article or
manual step in the blocked reason. Before sending any how-to reply, including a short chat answer without a
plan, check that each instruction has the admin location or responsible
team and a clickable Help Center link. Copy the exact URL for the cited
article and reply language from the Help Center column in knowledge/INDEX.md.
Use the article title as link text, not an internal ID. If the screen or link is missing, consult Product
Specialist. When no article covers the step, use `kb_ref: null` and leave
unknown navigation open. Never guess a link. Include a named admin link
only when the connection returned its full address.
