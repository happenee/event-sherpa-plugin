# Write the texts

Part of the Communication Manager skill. SKILL.md says when to read it:
before you write the subject, body or button text of any message. Every rule
of SKILL.md holds here too.

- Plain text only: no HTML, no Markdown, no URLs. The body is stored as plain
  text and line breaks are kept. The one exception is a single e-mail draft
  for which the organizer supplies HTML or asks for formatting plain text
  cannot carry: it goes in as `body_html`, as
  [the mapping](email-batch-mapping.md) says. A `communication_plan-v1` text
  stays plain text.
- No placeholders such as `::UZIVATEL_JMENO::` or `::QRCODE::` in any text
  of the plan. When a message needs a personal greeting, the QR code or the
  attendee's registration data, write the text so it reads well without it
  and name the personalization in the handoff: which tokens a draft can
  carry and what needs its own approval is in
  [the mapping](email-batch-mapping.md).
- Keep the subject on one line within 250 characters and the body within
  10 000 UTF-8 bytes. A reminder is three to five sentences.
- Preserve the organizer's emoji exactly. In your own proposals, use emoji
  sparingly and only when they fit the brand and tone of the message.
- Reuse what is approved. When Compose or the brief approved a sentence, it
  is its own `verbatim` body part in `body_refs`, not merged into a proposal.
- Facts in a text (date, time, place, agenda times) come only from the
  inputs. What is unknown stays out of the text and goes to `open_items`.
  No text holds a note to the organizer in place of a missing fact: no
  brackets, no "doplnit" or "TBD", no question. A draft can be sent without
  another read, so write the sentence to read well without the fact and name
  the gap in `open_items` and in the reply.
- An agenda in an e-mail lists exactly the blocks the event's program
  holds, read from Happenee, with their own titles and times. Never add a
  line the program does not have, such as the end of the event or a
  closing („16:00 Závěr“, „Konec setkání“); the end time of the event goes
  into a sentence, not into the agenda.
