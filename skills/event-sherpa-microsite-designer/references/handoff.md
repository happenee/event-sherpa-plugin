# Handoff, manual steps and what stays blocked

Part of the Web Designer skill. SKILL.md says when to read it: before
you write manual steps or a handoff, and before anything is saved through the
connection. Every rule of SKILL.md holds here too.

This skill itself writes nothing. Use the connection for steps its current
tools support; the remaining steps are set up by a person. The microsite is
already public: its content and the shared Cover image change immediately,
so every save to them waits for approval as the section "Rules every role keeps" in
SKILL.md says.

- `manual_steps[]` say, per admin screen as the knowledge base names it
  (Microsite události, Obsah, Nastavení grafiky), what to set, with `refs`
  to the plan entries and `kb_ref` to the article.
- Before you call a step manual, check what the connected tools accept for
  this event; their schemas decide, not a list in this skill. Public
  content still waits for approval of the exact preview. `blocked_operations[]`
  list only what no connected tool writes, each with the `manual_step` that
  does it by hand.
- The registration button keeps the admin's four positions in the plan.
  `top` and `bottom` are the same values of the microsite tool's
  `registration_button_position`; `middle` and `auto` have no verified
  equivalent there and stay a manual step on Microsite události. The tool's
  `both` and `hidden` have no plan value: when the input asks for one, add
  an `open_items` entry of kind `verify` and leave it to a person.
- With Paid tickets, the place of the ticket offer among the tabs is the
  Vstupenky row on Microsite události (KB 03.01), not the registration
  button. The plan has no section for it: when the input places the ticket
  offer, write a manual step that drags the Vstupenky row there, with
  `refs` to the sections around it.
- Only for a new event, the structure of Venue, Contact, Agenda and Speakers
  may go to `preview_event_creation` as `handoffs[]` with
  `arguments.module_types` from `locality`, `contact`, `sessions`,
  `speakers` (code names of the creation tool, not product terms). It
  creates the features empty, not yet Published in the attendee app but
  already shown in the microsite menu; say so in `note`. One handoff
  per event: when the app plan of the same story already hands these over,
  do not repeat it. The agenda itself goes from Compose through
  Content Manager using the server program contract, not from this plan.
