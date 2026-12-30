# Deciding facts: programme, people, partners and content

Apply [settings from the facts](settings-from-facts.md) to the relevant rows.
The KB column identifies articles by collection and number.

## Programme

| Setting | Deciding facts | Direction from the knowledge base | KB |
|---|---|---|---|
| Which content features to use (Program, Řečníci, Sponzoři, Vystavovatelé) | does the guest choose between blocks, move between places, keep time; do people and partners matter to the guest's decision | Program when people choose or move; Řečníci and partners when they matter to the guest; never show an empty feature | 01.06 |
| Session type (Přednáška, Workshop, Časové sloty, Přestávka) | does the session need registration and a capacity; are these individual time slots | no registration → Přednáška; registration with a capacity → Workshop; rides, consultations, meetings → Časové sloty; decide before creating sessions. Keep the plan’s block types and check supported native types separately | 03.06, 03.07 |
| Registration blocks | should the guest pick 1 of N parallel workshops, or build their own itinerary | a limited choice → a block with a maximum; a free itinerary → no block; one type per block | 03.08, 03.11, 03.06 |
| Povolit souběžné registrace v rámci tohoto Programu | a conference with parallel tracks, or workshops | yes for a conference, usually no for workshops | 03.06 |
| Programme filters (Zobrazit filtr for Typ, Místo, Štítky) | parallel tracks and rooms | parallel tracks → Typ, Místo, Štítky; a simple programme → Typ is enough; keep Místo on when the microsite quick filters use it | 03.11 |
| Places in the Program, or Lokalita only | number of rooms, buildings, stations | one room on one day → Lokalita is enough; several rooms or stations → Místa, and `place` on each block | 03.02, 03.06, 03.10 |
| Slot length and the gap between slots | the real length of a full round; number of instructors, cars, stations | a realistic length plus a reserve; no two parallel rows sharing one instructor; an unknown length is measured in a trial | 03.09, 03.10, 07.09 |
| Time limit on session registration | do workshops open at another time than the event registration; when the programme closes | use the registration window, not the state Skryto | 03.08, 07.10 |
| Upozornění účastníkovi při změně registrace na session and Odeslat ICS účastníkovi | bookings the guest must have in the calendar | both on; ICS does not go out without the notice | 03.08, 07.09 |
| Přiřadit do skupiny po registraci | should workshop attendees get messages or see something of their own | on, with the workshop's own group, not one used as a lasting segment | 03.08 |
| Omezit počet registrací | the room and the content of the workshop | capacity by the room; there is no waiting list, so for a full workshop prepare another session or run | 03.08, 07.01, 07.03 |
| Viditelnost and Registrace pouze pro vybrané skupiny | a workshop for some guests only | visibility first, then registration | 03.08, 03.07 |
| Rozbalit časové sloty v programu | are slots the core of the programme (rides, consultations) | on | 03.09 |
| Zobrazit datum v detailu session | multi-day event | on | 03.06 |
| Zobrazit časové pásmo | online or hybrid event with guests from several countries | on | 03.06 |
| Upozornění organizátorovi při změně registrace účastníka na session | a workshop where someone plans catering or materials | on, with the addresses filled in | 03.08 |
| Custom session types | number of sessions; need for own names (Keynote, Panel) | a few sessions → the four default types are enough; a custom type inherits its base's behaviour | 03.07 |
| One session, or several sessions with slots | slots split between several speakers; group bookings | several speakers or groups → several sessions | 03.09 |
| Show the remaining capacity of a workshop | should the places left be visible | **Ask.** Clearer for guests, but it can push them to register quickly | 03.08 |
| Odhlášení ze session | until when numbers can change; ride bookings | **Ask.** The deadline also applies to switching a slot | 03.08, 03.09, 07.09 |
| Questions at event level, or on the session (Engagement tab of the type and session) | number of rooms and parallel tracks; online format | one room or online → Otázky for the whole event; a parallel programme → questions on each session | 03.24 |
| Hodnocení session on the type or the session | feedback on single sessions or bookings | **Ask.** Enable ratings for this type, for individual sessions or neither? Reuse the App Designer decision | 03.07, 03.10 |

## Speakers

| Setting | Deciding facts | Direction from the knowledge base | KB |
|---|---|---|---|
| Úroveň zobrazení | how many keynote speakers | Nejvyšší only for the 1 to 3 most prominent, the rest Základní | 03.03 |
| Speaker state: Publikováno, V programu, Skryto | moderators and internal presenters; unfinished profiles | moderator or internal person → V programu; unfinished → Skryto | 03.03, 03.19 |
| Speaker country | international or domestic event | fill in at an international conference, leave empty at a domestic one | 03.03 |
| Speaker also as an attendee, and the group Řečníci | should the speaker pass entry, use the app, get a different invitation | assign their contact to the event and let them complete registration; a group for different communication | 03.03 |

## Partners

| Setting | Deciding facts | Direction from the knowledge base | KB |
|---|---|---|---|
| Display on the microsite and app home page (on the category) | number of categories and logos | only the 1 to 2 top categories on the home page, the rest in the Sponzoři section | 03.12 |
| Sponzoři, or Vystavovatelé | does the partner have a stand, representatives, meetings | logos and tiers → Sponzoři; a profile with a stand, representatives and meetings → Vystavovatelé | 03.12, 03.13, 07.04 |
| Sponsor categories | the real partnership tiers and their benefits | categories by the sponsorship structure; propose hiding unused defaults | 03.12 |
| Exhibitor categories, places and tags | how visitors search (field, problem); the stand layout | every exhibitor at least one filter; tags by how people search | 03.13, 07.04 |
| Exhibitor representatives | should there be meetings at the stand | add representatives as attendees, tell them and let them set their available times; otherwise no meeting can be booked | 03.13, 03.16 |
| Walk-in visit, or a booked meeting or consultation | does the specialist have limited time; repeated consultations or demos | limited time → bookings; the organizer's consultations → Workshop or Časový slot in the Program | 07.04, 07.02 |
| Akce po kliknutí na logo | what we have on the sponsor: description and contacts, a website only, nothing | description or contacts → Profil sponzora; a website only → Webové stránky sponzora; neither → Bez události | 03.12 |
| Exhibitor order (manual, by number, alphabetical) | do exhibitors have stand numbers; is an order agreed in contracts | stand numbers (guests look for a stand) → Podle čísla; agreed prominence → manual; otherwise Abecedně | 03.13 |

## Location, contact and custom content

| Setting | Deciding facts | Direction from the knowledge base | KB |
|---|---|---|---|
| Number of Vlastní obsah instances | size of the event | a small event 1 to 3 instances (typically FAQ, Parking, Organisation); 10 is overcrowded | 03.05 |
| Form of Vlastní obsah: Textový blok, Obrázek, Text v detailu, Externí odkaz | length and kind of the information | a short FAQ or instruction → text block; a site map → image; a long FAQ and transport → text in the detail | 03.05 |
| Splitting a long FAQ | length of the FAQ | split into instances (Před událostí, Den události, Po události) | 03.05 |
| Kontakt: number of people and phone | size of the event; who really answers the phone and the mailbox | at larger events contacts by topic; a phone only when someone answers it, possibly only for the event day | 03.04 |
| Zobrazit pouze vybraným skupinám (Lokalita, Kontakt, Vlastní obsah) | some guests have another place, their own assistant or sensitive information | limit to the group (VIP, partners, speakers) | 03.02, 03.04, 03.05 |
