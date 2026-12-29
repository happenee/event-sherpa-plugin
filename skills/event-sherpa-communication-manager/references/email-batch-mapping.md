# From a message to an e-mail draft

The admin's MCP saves an e-mail as an unsent draft of the E-mail campaigns
module: `prepare_event_email_batch` previews it, `save_event_preparation`
saves the requested private draft without another confirmation and
`get_event_email_batch` reads it back. Nothing in this path sends, schedules
or queues an e-mail. Sending and scheduling are separate operations the
person approves on the Happenee card or through the review link; without a
tool for them they remain manual.
Communicate writes nothing itself; this page says
how one message of a `communication_plan-v1` becomes the input of
`prepare_event_email_batch` when the organizer asks for a draft.

## Which messages convert

Only a message whose `module` is `email-campaigns`. The two other modules
have their own tools, each with its own preview and read back:

- `invitation-email`: the content of the default Invitation e-mail
  (`invitation_subject`, `invitation_body_html`, `invitation_button_label`)
  through `preview_event_microsite`, as its description says; never for a
  targeted invitation, which is a campaign.
- `confirmation-email`: `preview_event_registration_confirmation`. An
  inactive template with registration closed can be saved as private
  preparation; an active template affects participants and needs the
  person's approval of the preview.

When the conversation offers no such tool, the message goes to
`blocked_operations` with the manual step in the administration.

A message with an open slot (`text: null`) does not convert until a person
approves its text. A message listed in the `refs` of a story change does not
convert until a person approves that change; the story changes themselves are
never written, only shown next to the preview.

## Mapping

| `prepare_event_email_batch` | From |
|---|---|
| `event_id` | the authorized target event; never from the plan |
| `language` | `language` of the plan |
| `subject` | text of `subject_ref` |
| `body` | texts of `body_refs` in order, joined with one blank line; plain text |
| `body_html` | instead of `body`, only for HTML the organizer supplied or formatting they asked for that plain text cannot carry (headings, lists, a table, bold, colours, an image saved for the event): one sanitized HTML fragment. Send exactly one of `body` and `body_html` |
| `group_ids` | the real ids of the message's `audience.groups`, read from an authorized result; never inferred from a name. `[]` when the audience names no group |
| `send_type` | always sent; never omitted, because an omitted segment means `all` with the event's administrators. `all` only when the organizer explicitly chose everyone. From `audience.state`, one state per message, matching the status buttons on the campaign's Sending tab: `all` → `all` (Všichni / All, includes the event's administrators), `registered` → `registeredAttendees` (Registrovaní / Registered), `not_invited` → `noInvited` (Nepozvaní / Not invited), `no_reaction` → `invitedNoReaction` (Bez reakce / No reaction), `unread_invitation` → `unread` (Nepřečetli zvací e-mail / Did not read), `attended` → `came` (Účastníci na místě / Attendees on site), `viewed_web_app` → `visitedLive` (Zobrazili webovou aplikaci / Viewed web app), `not_viewed_web_app` → `notVisitedLive` (Nezobrazili webovou aplikaci / Did not view web app). `registeredAttendees` and `invitedNoReaction` leave out the event's administrators; every other segment may include them, so say so |

**A state is never a group.** Target a state only through `send_type`.
Never create, propose or pick a group (such as "everyone", "registered" or
"all attendees") to stand for a state, and never ask the organizer to make
one. Groups narrow a state only when the plan's audience names a real
group of the event; otherwise `group_ids` is `[]`.

Refuse instead of trimming or guessing when:

- `audience.state` is `null`: the audience is still open, so ask whom the
  message is for before any preview;
- the phase does not admit the state: a `registration_reminder` goes only
  to `no_reaction`, as [plan the messages](plan-the-messages.md) says;
- the subject is longer than 250 characters, has a line break, or is empty;
- the body is empty or exceeds 10 000 UTF-8 bytes for `body` or 20 000 UTF-8
  bytes for `body_html`. Count all bytes, including emoji;
- a text taken from the plan contains a `::PLACEHOLDER::` or a requested
  personalization uses one the tools do not allow;
- `body` contains HTML tags: they would show as text, so the HTML goes into
  `body_html`;
- `body_html` is a whole document (`<html>`, `<head>`, `<body>`) or holds a
  script, a stylesheet, a CSS function or an image other than one saved for
  the event;
- a group of the audience has no id from an authorized read, or an id is
  given for a group the audience does not name;
- more than 50 groups would be sent;
- a `verbatim` subject or body part has whitespace or a blank line at either
  end, or a carriage return: the draft stores texts trimmed with plain line
  breaks, so the approved text would change. Fix the source text, or a person
  changes its authority; never trim it quietly. Proposals and editable texts
  are trimmed.

The preview of a `body_html` draft returns the HTML as Happenee stores it.
Show that, not the input, and when it dropped part of what the organizer
gave, say which part.

The texts of a `communication_plan-v1` stay plain text without
placeholders. Only in a single draft the organizer asks to personalize, the
native identity tokens the tool descriptions of `prepare_event_email_batch`
and `preview_event_email_concept_change` allow may go where those
descriptions allow them, and in the body only `::QRCODE::` as a standalone block and
`::LIVEPORTAL_LINK::` as a whole link target. Any other placeholder is
refused. A `::QRCODE::` needs the QR codes prepared through
`preview_event_email_personalization` for the saved concept, a separate
operation the person approves; saving the text creates no codes. Without
that tool the QR code stays a manual step.

## When the preview refuses

The administration checks the draft again and refuses it, among other cases,
when the language is not one of the event's languages, when the event has
more than 1000 assigned users, when a group is not available to the person,
or when the selection holds an invalid or duplicate e-mail address. Say what
was refused in plain words and that the message stays a manual step in E-mail
campaigns. Do not change the language, the groups or the text to get around a
refusal.

## What the draft does not carry

The saved draft has the registration button hidden, no ICS file, no PDF
ticket and no header image of its own. A person finishes the rest in the
administration, in the E-mail campaigns module:

- the registration button, its text and where it leads (`cta.link_type`);
- the ICS file or PDF ticket (`attachments`);
- the content in every other language of the event; the administration does
  not send a campaign with a language missing;
- a placeholder the tools do not allow;
- sending or scheduling (`timing`); a scheduled send is not a sent one and a
  sent one is not a delivered one.

## Check the audience and report the saved draft

Check the subject, body, language and groups the preview returns against the
requested draft. If the actual audience differs, keep the draft unsaved and
explain the mismatch. After a successful save, say plainly:

1. How many recipients the draft reaches (`recipient_count` from the preview),
   and whom, in words, by the name of the send button its `send_type` matches
   ("Registered", "No reaction", "Not invited" …), and whether the event's
   administrators are left out; with groups, only the people of that state
   inside those groups. Never the `send_type` value itself.
2. When neither `send_type` nor `group_ids` narrows it: the draft reaches
   every eligible user of the event, administrators included. An empty list
   is not an empty audience.
3. That saving the draft sends nothing, and which manual steps above remain.
4. That the saved campaign is Not scheduled (Nenaplánováno) and the
   organizer can edit it in the admin or through the chat.

Save only the current matching preview, with its `operation_id` and
`proposal_hash`. A changed text, group or recipient count needs a new preview;
a change outside the agreed scope needs a new decision. Before sending (including a test), scheduling,
deleting or making an immediately visible change, show the concrete content,
audience, timing and effects and obtain explicit approval as the section "Rules every role keeps" in
SKILL.md says. Report only
`verification: verified` from `get_event_email_batch` as a saved draft.

## Invitation e-mail is not a campaign

The Invitation e-mail and the Confirmation e-mail live in their own
modules; their ids are never a campaign `template_id`, and the campaign
tools never read or send them. A refusal after such a mix-up is your
mistake, not a fault of Happenee.

## Send dates

A send date from the plan is a proposal until the campaign is scheduled
with its own approval. Next to a saved campaign write it as "proposed
date, Not scheduled" („navržený termín, Nenaplánováno“), never next to
"saved" as if it were set.

## Test e-mail

Offer a test e-mail through the connection only when the connection lists
`preview_event_email_test` for this event and its preview does not refuse.
For a campaign pass its `template_id` and the current `source_hash` from
`get_event_email_concept`; for the Invitation e-mail pass `source:
invitation` and leave out `template_id` and `source_hash`. Either test
sends only after the person approves the shown message and recipient.
Where it is missing or refused, never promise one and never send the
campaign to a small group or to the organizer as a substitute: say that the
organizer sends the test to themselves from the admin (Individual sending in
the e-mail's detail), in every language of the event.
Say you tried a test only when you called the test tool; reading the
e-mail is not an attempt.
