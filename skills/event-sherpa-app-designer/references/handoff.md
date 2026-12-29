# Handoff, manual steps and what stays blocked

Part of the App Designer skill. SKILL.md says when to read it: before you
write manual steps or a handoff, and before anything is saved through the
connection. Every rule of SKILL.md holds here too.

This skill itself writes nothing. Use the connection for steps its current
tools support; the remaining steps are set up by a person. A feature
published in the app shows to attendees at once, and the shared Cover image
also changes the microsite and the e-mails, so every save to them waits for
approval as the section "Rules every role keeps" in SKILL.md says.

- `manual_steps[]` say, per admin screen as the knowledge base names it
  (Účastnická aplikace, Obsah, Engagement, the engagement settings of a
  session without naming its tab, as "Engagement on a session" in
  [the feature vocabulary](features.md) says),
  what to set, with `refs` to the plan entries and `kb_ref` to the article.
- Names and order of features the event already has in the app go through
  the app navigation tool when the connection offers it; its preview says
  what can change and with which effects.
- To enable Networking, Questions, Polls, Survey, QR ticket or Notifications,
  check the connected tools. If `get_event_app_navigation` offers
  `view="features"` and `preview_event_app_navigation` accepts
  `changes.enable_features`, read that view for this event. Check
  `state.features` for availability and whether the feature is already enabled.
  Use its `source_hash` to preview only the requested available changes.
  Explain the returned audience restriction and that published content may
  become visible. Name groups or content only if the preview identifies them.
  Confirmation requires `event-app:publish` and approval of the exact preview.
  After renewed access, read and preview again. Verify the original operation.
  Enabling a feature does not send a notification or open a poll or survey.
- Put unsupported steps in `blocked_operations[]`, each with its
  `manual_step`: for example, changing tiles or group visibility. If this
  connection offers only names and order, leave feature activation manual.
  Use separate content or engagement tools only for operations they offer.
- Only for a new event, the structure of Venue, Contact, Agenda and Speakers
  may go to `preview_event_creation` as `handoffs[]` with
  `arguments.module_types` from `locality`, `contact`, `sessions`,
  `speakers` (code names of the creation tool, not product terms). It
  creates the features empty, not yet Published in the attendee app but
  already shown in the microsite menu; say so in `note`. One handoff
  per event: when the microsite plan of the same story already hands these
  over, do not repeat it. The sessions themselves are not in this plan:
  the agenda's blocks may go into the same creation preview as
  `program_blocks` (the section "Rules every role keeps" says how), and
  later blocks through a program change; neither writes session
  engagement.
