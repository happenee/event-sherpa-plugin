# What the admin accepts

The admin's MCP writes the first registration setup of an event: three
settings and the questions of the Registration form. This page is what the
write accepts as of `registration-v1`; when a tool result says otherwise, the
tool result wins and the plan follows it.

## The tools, in order

1. `get_event_registration(event_id, culture)` reads the current settings, the
   form with its exact `q:ID` and `o:ID` references, `source_hash`,
   `editability` and `form_editability`. A readable form is not necessarily
   editable: respect `blocking_reasons`.
2. `preview_event_registration_change` takes `event_id`, `culture`, the
   exact `source_hash`, optional `archetype` and partial `settings` and/or
   `form`. It saves nothing and returns the exact proposal, its
   `proposal_hash`, the resulting configuration, company rules and warnings.
3. The organizer approves the entire proposal on the Happenee card
   (`show_event_result(view=change)`), or in a client without cards through
   the review link in the signed-in administration, when it changes the
   capacity or the deadline, enables the form or adds its first question,
   even while registration is closed, and when it may open registration,
   deletes content or changes a form participants already see. Approval
   works as the section "Rules every role keeps" in SKILL.md says. Other
   eligible preparation of a closed registration within the organizer's
   requested scope is saved with `save_event_preparation(kind=registration)`,
   the current operation id and the exact proposal hash, without another
   confirmation.
4. `get_chat_event_registration_change(operation_id)` reads the result back.
   Only `verification: verified` proves the saved state; it also maps each
   `new:` reference to its saved `q:ID` or `o:ID`.

When the direct path is not enabled, `prepare_event_registration_change` takes
the same input and returns a link where the person approves the change in the
admin. A preview expires after 30 minutes. Use the original proposal while
Happenee still accepts it. If its dependencies have changed or it has expired,
read again and prepare a fresh preview. A changed consequential preview needs
new approval.

## When the write is possible

Only for an event in its initial closed state: registration deadline still
`2000-01-01 00:00:00`, hidden from the event list, timezone `Europe/Prague`,
no paid tickets, no PIN login and no open web attendee app. For initial
settings, follow `editability.allowed`; non-admin memberships block these
changes. To edit only the questions, send only `form` and follow
`form_editability.allowed`. Contacts alone can be present on a supported
form; stored answers, group restrictions or automatic assignments can block it.
Show the blocking reasons returned by the connected server, including on an
older version that restricts form edits after contacts have been assigned.
For later deadline or capacity changes, contact fields and the restriction
to assigned contacts, see [the lifecycle preview](#the-lifecycle-preview).

**Registration is closed only by the initial deadline `2000-01-01 00:00:00`.
A future deadline or no deadline may open the registration links at once,
even when the event is hidden from the event list; a past one is a deadline
that has already passed.** Hidden does not mean private. Say what the preview
returns about opening before the person approves. When the plan restricts who
may register, the restriction is approved and read back as verified before any
preview that may open registration.

## Settings

| Field | Accepts |
|---|---|
| `registration_deadline` | `null` (no deadline) or an unambiguous local `YYYY-MM-DD HH:mm:ss` in `Europe/Prague`; a time inside a daylight saving change is rejected |
| `capacity` | integer 0 to 2147483647; `0` is unlimited; counts confirmed and approved attendees, not companions |
| `approval_required` | `true` or `false` |

Omitted settings stay as they are. A proposal must change something.

## Form

- `enable: true` switches the Registration form on; switching it off is not
  supported.
- Questions are partial upserts with `ref`, `type`, `label`, `description`,
  `state`, `position`, `allow_other`, `min_selections`, `max_selections` and
  `options`. A new question needs `type`, a non-empty `label` and `state`; a
  new choice question needs at least one option, and a new option needs a
  `label`. Omitted questions, options and fields stay as they are.
- Types: `text`, `singleSelect`, `multiSelect` and `infoText`, a plain-text
  information block with no answers, options, Other or selection limits. The
  type of an existing question cannot change.
- States: `required`, `optional`. A follow-up hidden by branching never blocks
  the submit; a shown required one does.
- `min_selections` and `max_selections` (1 to 301, or `null` to remove) only on
  `multiSelect`; minimum not above maximum, neither above the number of options
  plus Other. A required question still needs at least one choice.
- `branches` is a list of `{option, shows}`; it replaces the questions an option
  reveals. `shows: []` removes them. Self-reference, foreign references and
  cycles are rejected.
- References: existing `q:ID` and `o:ID` exactly as read, never matched by
  label; new ones `new:<token>`, unique across questions and options.
- Texts are plain text, stored escaped. After escaping (`&` counts five
  characters, `"` and `'` six, `<` and `>` four) a question label has at most
  150 characters, an option label 100 and a description 2000. Line breaks
  and other control characters are rejected. Preserve supplied emoji exactly.
  In proposed copy use emoji only when they fit the brand and tone.
- The resulting form holds at most 80 questions, 300 options and 600 branch
  edges, with at most 80 questions revealed by one option.
- An existing non-empty description can be replaced but not cleared; leave it
  out to keep it.

A successful write puts the form under Event Sherpa's management, which turns
on server checks of required answers and limits at submit.

## What the write does not carry

| Wanted | Where a person does it |
|---|---|
| contact fields without the lifecycle permission, custom fields without their id | Registration form, Contact details tab |
| information text that does not fit an `infoText` block, text after submit, button position | Registration form |
| access settings other than the restriction to assigned contacts, domain lists | Event settings, Access and registration settings; domain lists through customer support |
| other question types (date, number, file, country, limited capacity choice, accommodation) | Registration form, Additional questions |
| group assignment by answer, visibility of questions or options for groups | Registration form and Contacts and groups |
| deleting a question or option, changing a type | Registration form |
| privacy notice, consents beyond legitimate interest | Workspace settings, Personal data protection |
| confirmation e-mail with QR code, PDF ticket and calendar file | Confirmation e-mail and Event settings |
| invitations, reminders, campaigns | the communication skill |
| microsite buttons and texts, Attendee app | the microsite and app skill |
| tickets, payments, PIN | Tickets and Event settings |

## The lifecycle preview

`get_event_registration_lifecycle` reads the current values and
`source_hash`; `preview_event_registration_lifecycle` prepares a change of
capacity, deadline, approval, contact fields or the access policy, with exact
before and after values and effects. Contact fields need the
`event-registration-fields:write` scope besides the lifecycle one. The
organizer approves the exact preview on the Happenee card or through the
review link; contact fields apply to the next submissions right away.

| registration_plan-v1 | `changes` |
|---|---|
| `contact_fields` `first_name`, `last_name`, `phone`, `job_title`, `company`, `company_id`, `country`, `twitter`, `linkedin` | `contact_fields.standard` `name`, `surname`, `phone`, `position`, `company`, `reg_number`, `country`, `twitter`, `linkedIn` with the same state |
| `email` | not sent; it stays required |
| `custom` | `contact_fields.custom` with the `id` read from `get_event_registration_lifecycle`; never matched by a guess |
| `registration_restriction: assigned_contacts` | `access_policy: assigned_contacts`; it replaces inherited or domain restrictions, does not assign contacts or open registration, and is unsupported with automatic app enrollment |

`contact_fields.custom` in the read reports the current `state` and
`default_state`. A `source` of `company` means the workspace default applies;
`event` means this event overrides it. The original creator of a historical
field requires separate evidence. Email stays required and hidden fields keep
their data.

Wording of a consent is a text, not a consent record. The write never records,
changes or collects a consent, an answer or a personal link.

## Conversion

`scripts/to_preview.py` in the skill's source converts a plan to the preview
arguments deterministically and refuses what does not fit instead of cutting
it. A client without the script applies the same mapping by hand
([the contract](registration-plan-v1.md#mapping-to-the-preview-input)): every
option with a non-empty `shows`, and every existing `o:ID` option, becomes one
`branches` entry. A held question is never in `shows`; an existing `o:ID`
option that names one gets no entry until the story change is approved.
