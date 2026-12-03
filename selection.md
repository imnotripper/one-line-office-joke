# One-Line Office Joke Laugh-Off — candidate selection

Brief: one line, a single joke about office life, no more than 200
characters. A judge model reads entries in pairs and picks the funnier of
each pair. The brief warns that recycled printer-and-Monday material falls,
so those families are banned outright. Judge weighs, most important first:
(1) a funny one-line joke on office life, (2) a sharper comic payoff — a
real joke, not a bland or predictable line, (3) specific — a concrete
detail, situation or behaviour, not generic office griping, (4) vivid — a
sharp, memorable image in a few words, (5) lands like a punchline — setup
and twist to a funny final beat within one line. Field study (visible
titles at discovery, 330 entries): plant jokes, thermostat war, commute
meeting — all crowded; this entry avoids plant/thermostat/printer/Monday/
commute entirely. Gate: 1–200 chars, single line.

## Candidates
1. "My out-of-office reply says I'm on holiday; my calendar says I'm in a meeting about my out-of-office reply."
2. "HR asked me to describe my ideal work environment, so I wrote 'the one where my chair is still mine when I get back from lunch.'"
3. "Our standup lasts fifteen minutes because nobody stands up for anything, including the agenda."
4. "I renamed the file final_FINAL_v2_REAL.docx and now Legal thinks it's a binding contract."
5. "My performance review says I need to be more visible, so I started replying-all to everything, including my own emails."
6. "The office fridge has a sign saying 'label your food', so I labelled mine 'evidence' and nobody touches it now."
7. "'Per my last email' is just 'I already told you' wearing a tie."
8. "My headphones aren't playing music; they're a tiny office with a closed door and a very strict receptionist."
9. "The birthday card went around the office so many times it got promoted before I did."
10. "IT closed my ticket as resolved because the problem was me, and honestly, the ticket agrees with them."

## Duel (pairwise, rubric order: on-topic > funnier > specific > vivid > punchline)
- #7 vs #9: #7 wins — both land on a final twist, but #7 is tighter (63
  chars), the "wearing a tie" image is instantly vivid, and "Per my last
  email" is the most office-specific artifact in the set; #9's promotion
  twist is strong but needs the card-circulation setup.
- #7 vs #1: #7 wins — #1's out-of-office/calendar loop is clever but takes
  two clauses to parse; #7 lands in one breath.
- #7 vs #5: #7 wins — #5's reply-all escalation is funny but the setup is
  longer; #7's punchline needs no setup.
- #7 vs #8: #7 wins — #8's headphone-office metaphor is vivid but gentler;
  #7 has the sharper comic turn.
- #9 vs #1: #9 wins — the promotion punchline is sharper than the
  calendar loop.
- #9 vs #5: #9 wins — "promoted before I did" is a fresher twist than
  reply-all escalation.
- #1 vs #6: #1 wins — the out-of-office loop is more original than the
  fridge-label twist, which leans on the familiar office-fridge trope.
- #3 vs #10: #3 wins — the standup wordplay ("stands up for anything")
  is a cleaner joke than the IT-ticket shrug.
- #2 vs #4: #2 wins — the stolen-chair image is more specific than the
  final_FINAL filename meme, which is recycled internet material.
- #6 vs #8: #8 wins — the headphone-office metaphor is fresher than the
  fridge-label gag.

First duel winner: #7 (63 chars).

## Re-duel against the published judge brief (RULES.txt, read before bundling)
The kit's judge brief weighs criterion 1 first: the joke must centre on
"a meeting, a manager, a deadline, a cubicle or a commute" — an entry
that strays from one-line office life jokes loses to any joke about office
life. #7 centres on an email phrase, which is office life but none of the
five listed centres, so it risks losing criterion 1 against any
meeting/manager/deadline/cubicle/commute joke. Re-duel among the
criterion-1-passing candidates (#1, #2, #3, #5, #8, #9):
- #3 vs #1: #3 wins — one tight line, no throat-clearing (brief criterion
  4); #1's out-of-office loop takes two clauses to parse.
- #3 vs #8: #3 wins — the standup wordplay is a sharper laugh (brief
  criterion 2: a real laugh, not a polite smile); #8's headphone metaphor
  is gentler.
- #3 vs #2: #3 wins — the "stands up for anything" turn is a cleaner
  punchline than the stolen-chair observation.
- #3 vs #5: #3 wins — #5's reply-all escalation is funny but longer;
  #3 lands in one breath with the twist on the last three words.
- #3 vs #9: #3 wins — #9 centres on a birthday card (not one of the five
  listed centres); #3 centres on a meeting.
- #1 vs #5: #1 wins — the calendar loop is a fresher twist than reply-all
  escalation.

Winner: #3 (94 chars). LLM second opinion not applicable: llm-duel.mjs is
a calibration tool requiring an official_winner, and this competition is
open with blind rounds.

Verified by running main.ts: `wrote /output/entry.txt (94 chars)` — the
file on disk reads back byte-identical to the line above.
