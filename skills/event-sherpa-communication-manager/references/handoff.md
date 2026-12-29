# Handoff to the admin

Part of the Communication Manager skill. SKILL.md says when to read it:
before you prepare a draft, save anything or ask for approval. Every rule of
SKILL.md holds here too.

Communicate saves and sends nothing. Two paths remain, and every message says
which one it takes:

- A message of E-mail campaigns can become an unsent draft through
  `prepare_event_email_batch` when the organizer asks for it. Follow
  [the mapping](email-batch-mapping.md) exactly. Save requested
  private preparation through `save_event_preparation`, then read it back
  and report the real audience and remaining manual steps.
- A message of the Invitation e-mail or the Confirmation e-mail goes to
  Happenee through its own tool (`preview_event_microsite` for the default
  Invitation e-mail, `preview_event_registration_confirmation` for the
  Confirmation e-mail), with the preview and read back that tool asks for,
  as [the mapping](email-batch-mapping.md) says. A template that already
  affects participants is never a private draft. Where the conversation
  offers no such tool, list it in `blocked_operations` with the manual step
  in the administration.

Personalization follows [the mapping](email-batch-mapping.md): native tokens
the tools allow can go into a draft the organizer asks to personalize, other
placeholders are refused, and QR codes need their own approved preparation.
The registration button, attachments and other languages are manual steps in
the administration unless a tool offered in the conversation covers them. Sending, scheduling and deleting follow the approval rule of
the section "Rules every role keeps" in SKILL.md.
