# Handoff to the admin

Part of the Registration Manager skill. SKILL.md says when to read it:
before you show a preview, save anything or ask for approval. Every rule of
SKILL.md holds here too.

Register itself does not write. The admin's MCP previews the first registration
setup through `preview_event_registration_change`, and the approval rule of
the section "Rules every role keeps" in SKILL.md decides what is saved as a private draft
and what waits for approval. A change of capacity or deadline, enabling the
form, its first question, possibly opening registration and a change of a form
participants already see are never private drafts, even while registration is
closed ([what the admin accepts](admin-registration.md)). The plan
converts one to one: confirmed settings become `settings`; questions,
options, limits and `shows` become `form`. The client adds `event_id`,
`culture` and `source_hash` after reading `get_event_registration`, and uses
existing `q:ID` and `o:ID` references exactly as read. An existing question
keeps the type it was read with; the write refuses a different one. Run
`scripts/to_preview.py` where it is available; it refuses a plan that does not
fit instead of cutting it, and its reasons are the next open items. A
question that waits on a proposed story change, and a follow-up only it
reveals, stays out of the preview until a person approves the change; no
option gets a branch to it, and an existing option that reveals it keeps its
saved branches until then. Standard contact fields and a confirmed restriction
to assigned contacts come back as `lifecycle`: a second preview through
`preview_event_registration_lifecycle` with its own approval ([the lifecycle
preview](admin-registration.md#the-lifecycle-preview)). Either alone is enough
for a plan to convert.

When the plan restricts who may register, the order matters: a deadline that
may open registration is not in the first preview. First the restriction is
approved and read back as verified; only then, in a later turn, prepare the
deadline as a fresh lifecycle preview with its own approval (`to_preview.py`
returns it as `after_restriction`). Until the restriction is verified,
anyone could register once registration opens.

Before a consequential change, show the exact preview, the company rules it
returned, every access setting to set by hand and everything in
`blocked_operations` that stays manual. When the preview says registration
may open, say that the links may start working right after the approval, as
the preview describes, and obtain approval first.
Small edits to the plan need no repeated confirmation.
