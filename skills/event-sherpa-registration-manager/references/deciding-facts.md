# Deciding facts: registration and tickets

Apply [settings from the facts](settings-from-facts.md) to the relevant rows.
The KB column identifies articles by collection and number.

## Registration

| Setting | Deciding facts | Direction from the knowledge base | KB |
|---|---|---|---|
| Registration path: public link, personal link, nomination | invitation only or open; is the guest list known; should the link spread | invitation only → personal link or nomination; an open event that should bring as many people as possible → public link | 01.04, 04.06 |
| Omezení registrace: Pouze pro přiřazené kontakty | a publicly shared link for an invitation-only event; a paid event with personal links | on whenever it must be certain who registers | 03.01, 04.06, 02.04 |
| Automatická registrace, or Registrace s doplněním informací | further data (diet, transport, workshop, accommodation) or consents beyond the basics | contact details are enough → automatic; any further data or extended consents → with additional information | 01.04, 02.04, 02.10 |
| Schvalovaná registrace | limited capacity and a selection of guests; who approves and how fast; number of registrations; paid tickets | only with a named person and a process; approvals go one by one, so plan time for many; never with paid tickets | 01.04, 02.04, 04.02, 07.02 |
| Nominations and nominators | invitations and capacity split between several people (sales invite clients, a branch head picks people) | nominations when several people invite in their own name with their own limit; decide whether pending nominations hold places, companions too | 02.09, 01.04, 07.01 |
| Omezení registrace: Pouze povolené domény | internal company event; does everyone have a company e-mail | only when every eligible guest can use an allowed mailbox; state the limit in the invitation and on the microsite. **Support sets it.** Some people may have no company mailbox (07.10) | 01.04, 02.04 |
| Additional questions: what to ask | who uses each answer (catering, transport, hotel, the report recipient) | ask only for data with a named user; when the contact is enough, keep the form short | 07.01, 02.04, 07.10 |
| Přístup do události v účastnické aplikaci: Bez nutnosti vyplnění registračního formuláře | an internal event that collects nothing; consents or data needed | internal events where nobody should fill anything in; not when consents or data are needed | 02.04 |
| Viditelnost události v účastnické aplikaci: Pro všechny kontakty v Kontaktech a skupinách | internal event offered to the whole company | on for internal events every colleague should see; otherwise the default Pouze pro přiřazené kontakty | 02.04 |
| Conditional question, or Zobrazit otázku pouze vybraným skupinám | branching by an answer in the form, or by attendee type | by answer → conditional question; by attendee type (VIP, speaker) → visibility for a group | 02.06 |
| Depth of conditional questions | levels of branching | two levels at most; more → split into two phases or ask by e-mail after registration | 02.06 |
| Question type single choice with an answer limit (type 6) | options with a fixed capacity: buses, evening programme, workshops in the form | limit places per answer, separately from the maximum selections per guest | 02.05 |
| Group assignment by answer | does the answer drive later communication, visibility or entry (on site or online, VIP, transport) | set before the form is published; it is not applied to earlier registrations | 02.06, 02.07, 07.06 |
| Required contact fields (company, job title, phone) | what the badge prints; what the hotel needs | company or job title on the badge → the field must be in the form; phone when the hotel requires it | 05.02, 07.02, 05.03 |
| Accommodation questions (arrival and departure date, arrival time) | guests arrive on different days; the hotel plans reception capacity | add them as additional questions before the hotel needs the rooming list | 05.03 |
| Accommodation and roommate choice (type 7): selection mode | room types; do guests know each other; how much the list changes | choose from the list, no preference, or single rooms only; for choosing, assign everyone to the event first; with many changes assign rooms after registration closes | 02.08 |
| Zobrazit možný počet doprovodů (and the QR Doprovod engagement feature) | may a guest bring a companion | handle companions with a type 6 question; QR Doprovod shows in the app only with that question | 02.05, 03.24 |
| Visibility of a single answer for a group | an offer for some guests only (VIP lounge) | make the answer visible to that group only | 02.06 |
| Custom contact field, or additional question | does the value hold across events or only for this one | lasting (department, internal ID) → custom field; one-off (T-shirt size, workshop slot) → question; choices, consents, dates and conditions exist only in questions | 02.14 |
| Show attendees the limit and the places left | for a single-choice question with limited answers only, not the overall event limit | **Ask.** Optional; the capacity is enforced even with the switch off | 02.05 |
| Additional consents in the form | marketing, photography, sharing data with a partner | show when such a consent will be used; on a paid event only with Registrace s doplněním informací | 02.05, 01.04, 06.03 |
| Maximální počet účastníků and Deadline pro registraci | venue capacity; catering and hotel deadlines | confirm the capacity and deadline with the organizer before setting them; an expected attendance („about 140 guests“) is not a capacity; without a number, an open item | 02.04, 04.10 |
| Odhlášení z registrace (Nepovoleno, Povoleno do data) | free or paid event; until when numbers can change | only on a free event; the date follows the operational cut-offs | 02.04 |
| Speaker as an attendee and the group Řečníci | should the speaker pass entry, use the app, get a different invitation | assign their contact to the event and let them complete registration; a group for different communication | 03.03 |
| Order: members first, then visibility | is the group filled yet | visibility applies at once, and an empty group means nobody sees the feature; until it is filled, only the organizer's test group | 02.07 |
| What to collect for the evaluation | the success criterion; who receives the report (client, partner) | agree the criterion and the report template up front; the report recipient decides what is worth collecting in registration | 07.10 |

## Tickets and payments

| Setting | Deciding facts | Direction from the knowledge base | KB |
|---|---|---|---|
| Free entry on a paid event: Individuální registrační odkaz or Individuální vstup zdarma, not a 100 % discount code | a guest list on a paid event; a marketing action you want to track | invited guest for free → individual link or Individuální vstup zdarma; a 100 % code only for a campaign whose uses you count | 02.10, 04.06 |
| Bulk registration link with Počet použití and a group | partners with an invitation quota | each partner gets their own link with a limit and a group „Partner XY“, set before sending | 02.10, 04.06, 04.05 |
| Přiřadit do skupiny on a ticket | several ticket types to tell apart at entry, in communication or in visibility (one-day and two-day, VIP) | on before sales start; the system infers nothing from the ticket name | 02.10 |
| When sales end | should tickets sell after the event; does every ticket have its own end of sale | keep Podle konce události; Vlastní datum a čas only for deliberate sales after the event; Neomezeně only when every ticket has Omezit období prodeje | 02.10 |
| Payment term of the proforma invoice (3, 7, 14, 30 days) | days left until the event | shorter than the days left; the term is cut to two days before the start anyway | 02.10 |
| Ticket state Neveřejné and ticket groups | partner or VIP tickets not everyone should see | Neveřejné (not Nepublikováno) and sales through the group's link | 02.10 |
| Ticket sold in a bundle | bulk partners, discount bundles; a need to buy other quantities | a bundle forces multiples; for a looser offer, two tickets (Standard and a bundle) | 02.10 |
| Možnost koupit vstupenku bez uvedení údajů o účastníkovi (tab Nastavení vstupenky) | companies buy ahead without knowing who comes | allow adding the attendee later | 02.10 |
| Payment options (card and transfer, card only, transfer only) | companies paying by invoice, or individuals; time until the event | **Ask.** The knowledge base gives only the options and their effect (receipt at once, or a proforma invoice) | 02.10 |
| Omezit maximální počet vstupenek | capacity of the venue or of an entry type | confirm the limit per ticket type separately from the whole event capacity. Leave unknown numbers open | 02.10 |
