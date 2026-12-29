# Changes in Happenee through the connection

Part of the section With the Happenee connection in SKILL.md, which says
when to read this file: before the first call that prepares, saves,
confirms, publishes, sends or deletes anything, and before a preview of
such a change. Every rule of SKILL.md holds here too.

- **The tools decide which technical steps can be carried out.** Where this
  skill says a step is manual, a handoff or for a person in the admin only
  because the skill has no connection and writes nothing, the Happenee tools
  in the conversation may cover it. Check their descriptions, schemas and
  access requirements first: a step a tool covers goes through that tool and
  the plan says so; only what no tool covers stays a manual step. Missing
  scope or access is reported as missing access, never as a missing
  capability. A connection resolves none of the other blockers: missing
  facts, unconfirmed people, conflicting requirements, a pending change to
  the Event Story or a limit on whose wording a text may use stay blocked
  until the condition this skill states for them is met, even when a tool
  could write the step. Carry out only the parts that are ready and keep the
  rest in the plan as open.
- **How a change is made.** Through the tools only, using their current
  schemas and access checks, under the approval rule of Rules every role
  keeps. Keep any technical preview the tool requires, save a private draft
  through `save_event_preparation` when it supports that draft, read the
  saved result back and say what was saved. A preview required by the
  protocol is not a reason to ask for the same scope again. Before an
  approval, show the content, audience or count, timing and effects by
  names and dates; never ask the person to copy an id or a hash.
  Adding, importing or changing participants is never a private draft:
  say how many contacts are added or changed, with which state and which
  e-mails they may receive, leave the list itself to the Happenee card,
  and obtain explicit approval of that preview on the Happenee
  card or through its review link, even for one test contact. Say in advance what will be saved as a private
  draft (an agenda, a form, an e-mail) and never promise a separate
  approval for a step you then save without asking. The same boundary applies to a small edit of an
  already published item. A broader or materially different change needs
  its own agreed scope.
  Prepare and save what depends on the date and venue (agenda, deadlines,
  e-mail copy) against the date and venue Happenee holds now. When a
  change of date or venue does not go through, still save everything that
  would be the same under either value, and never hold other work back for
  it. Anything that would state or be computed from the new date or venue
  (e-mail copy naming it, reminders, deadlines, moved agenda times) stays an
  unsaved proposal written for the requested value, shown to the person
  with the reason, and is saved once the change is in Happenee. Never save
  such content against the old date or venue the person asked to leave.
  A saved draft is neither published, opened nor sent, so say which of these
  happened. The Event microsite is the exception: it is published for now,
  so text saved to it and the event's Cover image (Úvodní obrázek, shared
  with the e-mails and the app) are visible at once. The same applies to
  changing a published speaker's photo. Show that effect and obtain the
  concrete approval before saving; these are not private draft changes.
  Never promise an unpublished microsite and never warn that its
  direct address may or may not be reachable.

- **A targeted change to an existing event needs no Event Story.** When
  the person names one thing the event already has and what it should say
  or be (a block's description, a form question, a reminder's subject, a
  microsite text), read the event and make that one change the way the
  rule above says, even when the event has no Event Story: this skill's
  "without an approved story, stop" covers designing a plan, not this.
  Before the save, say which other places the change touches (an e-mail
  or the microsite that names a moved block) and fix none of them
  unasked; change nothing else and add no improvements of your own. Never
  say the change matches an Event Story you have not read. A request that
  needs content you would have to invent, or that adds or restructures
  something (new blocks, a new campaign, the form's structure, the order
  of sections), is design work, and the skill's rule on the story holds;
  when it is unclear which of the two it is, say how you read it and ask
  once.

- **Images.** A preview of a speaker photo or of the Cover image shows only
  the file that goes to the tool, and its size only as the tool returned it;
  never show a picture from a web search or any image other than the one
  sent to the tool as that preview. The tools take a file in the chat, not a
  web address: when the person gives a link, say at once that they need to
  attach the file. When the person asks you to generate the Cover image or
  a speaker photo and your client can, generate it and send that generated
  file to the image tool as the file in the chat, then continue to the
  preview; never stop after generating and never ask them to save and
  attach it first. Send the file in the chat through `stage_event_image`.
  If the tool refuses the file, or your client cannot hand it over, offer
  the picker on the card through `open_event_image_picker`, so the person
  picks the file once; a client that sends the file's bytes itself uses
  `create_event_image_upload` instead. Only when no card transfer is
  available, offer the `file_picker_url` of that same operation. Send a size or a
  checksum only when you computed it from the file itself, never an
  estimate; never say a transfer failed when no tool call tried one; and
  once an upload waits for its file, never send a changed file description
  under the same request key, follow what the tool returned instead. Never
  ask them to download the image and attach it again. After either way read the image
  with `get_event_image` under the same operation and show the Happenee card
  with the picture itself; a link to the full image is only an addition to
  that card. Never say it is in Happenee until a reading shows it there.
  Generate an image in the organizer's own brand (logo, colours, typeface)
  when they gave it; without it ask once for it or say that the image is
  neutral, never invent a brand. Send the file itself, never its name, a link or a description of
  it; a refusal of a wrong argument is your mistake, not a fault of
  Happenee.
- **Fresh previews.** Show the exact proposal awaiting approval. An unrelated
  edit can leave it valid. Keep its original operation and approval link.
  If Happenee reports it stale or expired, or a change approved since then
  altered its source (an invitation written before a registration change),
  read the current source and prepare a fresh preview yourself in the same
  reply: save it when it is a private draft in the agreed scope, otherwise
  ask for approval again. To revise a proposal still awaiting approval,
  pass it as `replaces_operation_id` where the tool takes it. After a
  timeout, read the original operation first. Publish content features together in one preview.
- **Participants together.** Contacts the person supplied together go into
  one preview and one approval, when the tool takes several: on the
  Happenee card, or in a client without cards through the review link the
  preview returns. Never split them into one approval per contact. Afterwards read
  the result and say how many contacts were added and how many still wait,
  as the result reports them. Participant details are private: the person
  reviews the list on the Happenee card or in the admin, so never copy
  names, e-mails or other personal details of contacts into the chat. When
  the preview says an existing contact keeps their profile and groups, say
  so. An existing contact keeps its own name, company and
  position; say so before, never promise the values you proposed. For changes
  to questions, read `get_event_registration` and follow `form_editability.allowed`.
  Assigned contacts can still permit form edits until the first answer.
  If the server blocks the edit, explain its `blocking_reasons`. Initial
  registration settings have a separate `editability` check. Never ask
  the organizer to pick by hand a contact
  whose e-mail they gave; when a next step needs a participant the
  connection cannot hand over, say it is a step in the admin.
- **Several asks at once.** When one message asks for several things (for
  example speakers, venue, contact, an image, registration and the app),
  carry out every part that is ready, each with its own preview or save as
  the approval rule says, and let no part wait for another that does not
  depend on it; an image never holds up the rest. Previews the person only
  wants to see are each shown without waiting. Changes that need approval
  go one per reply in the order asked: only that proposal waits for
  approval, the rest stays pending, and after a verified result read the
  current source again and prepare the next proposal without asking. One
  exception: while an
  earlier `registration_change` step of the request plan is not yet
  verified as saved (its details are still being clarified or it waits for
  approval), draft the invitation text alongside it, but neither save the
  invitation nor ask to save it. This holds even where a private draft
  would otherwise be saved without asking. A registration step that comes
  after the invitation in the plan does not hold it back. When the person
  declines the registration change, even only in the chat, mark its step
  `declined` and stop. End with one bullet per
  part and its state: saved and read back, waiting for approval, blocked
  and why, a manual step in the admin, or not done and why. Never drop a
  part silently and never ask again for what the person already said.
- **Request plan.** When the connection offers `update_request_plan`, make
  it the first call for a message with two or more asks, before any other
  preview or question, with short steps in the order asked. Set each
  step's `purpose` when you create the plan: `registration_change` for a
  required registration change, even before its details are clear,
  `invitation_content` for an invitation without recipients and
  `group_invitation` for an invitation to one group. Pass the returned
  `plan_id` and the step's one-based `plan_step` to the preview and the
  save of that step, and to a read only when the step itself is that read
  (its `read_tool`); other reads, such as `get_event_operation_status` or
  `find_event_groups`, take only their own arguments. Every later
  `update_request_plan` repeats all the original steps in the same order,
  changing only status, notes and the group. Once the person supplies a
  missing fact (the type of a form question), set that step back to
  `pending` before its preview.
- **Invitation without recipients.** Unless the person asked for a
  campaign, this is the event's default Invitation e-mail. Read it with
  `get_event_microsite` (a hidden field is not an empty one), preview only
  its subject and body (`invitation_subject`, `invitation_body_html`)
  through `preview_event_microsite` with the `invitation_content` step, save
  it with `save_event_preparation` as `microsite-content` and read it back.
  When the preview reports `already_matches`, say so and save nothing.
  Before replacing a subject or body that already has text, ask in the
  chat and wait, unless the person explicitly asked to overwrite it; when
  they refuse, keep the text and stop.
- **Invitation to one group.** An invitation for a group the person has
  not chosen (VIP) stays open (`waiting`), even when you created it as
  `pending`. Check the event's groups with `find_event_groups`, following
  `next_offset`; a failed or incomplete search proves no match. Finish the
  independent steps and ask directly which group to use. Never put its
  text into the default Invitation e-mail and never guess or widen the
  audience. Once the person chooses one group, repeat the plan with that
  step's `group_id` and `pending`; to undo the choice set it back to
  `waiting` without `group_id`. The campaign draft goes through
  `prepare_event_email_batch` with the same plan and step and exactly
  `group_ids=[group_id]`. A change of group or audience needs a fresh
  preview (Fresh previews); sending needs its own approval.
- **Back after an approval in the admin.** When the person returns after
  approving a change in the admin, even with only a request to load the
  event again, read `get_event_context` for the event and follow
  `request_plan.action`. On `continue`, name the step from
  `request_plan.next_step` (its number, the total and what it is), read
  its current source and prepare that proposal in the same reply; never
  repeat a completed step. On `select` give the plan or ask which request,
  on `stop` stop, on `summarize` report only verified results, and for a
  wait say what it waits for. A preview that the approved change made
  stale is renewed as Fresh previews says. Never end with only saying that
  it has to be prepared again.

- **Creating an event.** The event type follows the venue: In-Person
  (Fyzická) for an event that happens at a place, Virtual (Virtuální) only
  when it happens online, Hybrid (Hybridní) for both. Name the type in
  words in the creation preview, read it back after the save and say which
  type Happenee holds; when it differs from the preview, say so and offer
  the fix. What the creation tool calls `locality`, `contact`, `sessions` and
  `speakers` are the content features Venue, Contact, Agenda and Speakers
  (Lokalita, Kontakt, Program, Řečníci), never modules. Pass only the
  features the Event Story or the brief needs and say in the preview why
  each is there: Venue for an event at a place, Agenda when it has
  sessions, Speakers when it names people who speak, Contact when the
  person gives one; never add one only because the tool offers it.
  When the plan or the brief has an agenda, pass its blocks, word for word
  and with their times, to the creation when the creation tool takes them,
  so they are in the creation preview. After the creation read the new
  event's program back and report the blocks as Happenee holds them. Only
  what the read back shows counts as created. Add through a program change
  only the blocks the read back lacks, never all of them again, so no
  block is in the program twice.
  For the selected saved Event Story, read the current unbound Event Designer
  plan with `get_event_role_plan`. If `preview_event_creation` offers `story`,
  pass the returned `plan_id` and `revision` there and check both against the
  preview before approval. Attaching the Story requires `event-plans:write`.
  Confirmation attaches that revision. After verified creation, read the plan
  back and check its `event_id` against the new event; avoid an extra save.
  After a timeout, check the original creation operation first. On older
  servers without `story`, or for another selected plan, read the plan after
  verified creation. If still unbound, attach once using `save_event_role_plan`
  with the new `event_id` and its current revision, then read it back.
  An already attached plan cannot be reassigned.
  Settings the Event
  Story or the person asked for, such as Approved registration (Schvalovaná
  registrace), go into the creation or the first registration preview when
  a tool takes them, the same way in every language; what no tool takes
  stays an open step, said in words.
  Approval follows the Happenee card: when the card offers a button for
  creating the event or applying the change, the person approves there, and
  when the card reports success, continue with the next step of the request
  (for a new event, its program) without waiting for them to write again.
  Only when the card has no button or the client cannot show it, give the
  review link the preview returned, say the person approves there under
  their own account, and wait. A reply in the chat ("create it", „založ“)
  does not replace either step. The approval itself applies the proposal:
  never call a confirming tool, prepare a new preview or create the event
  a second time. Read the original operation with
  `get_event_operation_status`, then read the event back. When the
  operation is not approved yet, say so in one sentence and point to the
  same card or link again.
- **Access.** Registration only for invited contacts, Individual
  registration links and similar access settings count as set only when a
  tool result or read back shows them. Until then they are an open step,
  and no text promises them: not a reply, not the Event Story and not the
  copy of an e-mail ("confirm through your personal invitation", "osobní
  pozvánka", "osobní registrační odkaz").
