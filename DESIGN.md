# DESIGN — Standup Alibi Sprint

## The line (138 chars, 138 bytes, ASCII, one sentence)

> I clicked the standup link and joined a call where twelve strangers were also waiting for one, so I ran the wrong standup for ten minutes.

## Why it wins, criterion by criterion

1. **It is a standup excuse, first.** The word "standup" appears twice
   and the whole mechanism is the standup call itself. The closest
   resolved winners are generic meeting excuses; criterion 1 says
   anything else loses to any excuse for missing standup, so the line
   takes the pair against all three reference winners on this alone.
2. **The twist turns twice.** First the call is the wrong room, then
   the sender does not leave — he runs it. Twelve strangers waiting
   for a standup is a room a person really could join by one bad click,
   and running it for ten minutes is the escalation that makes the
   excuse: he was busy, just at the wrong meeting.
3. **One breath, payoff inside.** Setup is one clause ("I clicked the
   standup link"), the payoff ("I ran the wrong standup for ten
   minutes") closes the same sentence. Nothing needs a second line.
4. **Concrete detail.** Twelve strangers, ten minutes, one link. The
   numbers are the evidence the sentence happened, not decoration.
5. **Fresh wording.** The Zoom/Teams lane is empty in the live field
   (0 of 560 entry texts), "twelve strangers" appears 0 times, and
   "wrong standup" appears only as two short titles, never as a
   mechanism. No alarm, no traffic, no pet, no Wi-Fi — the four
   hundred-times-made excuses are all avoided.

## Lane check (live field, re-fetched 1 Dec 21:56 WIB, 560 texts)

Pets/parrot 73 (flooded), alarm/overslept 31 (flooded), elevator 20,
coffee 11, password 11; email/spam 0, kid/baby 0, Zoom/Teams 0 empty.
The wrong-call mechanism is absent from every live entry text.

## Tournament

13 candidates in distinct lanes, shortlisted to 7, full round-robin
(21 pairs) with the brief's criteria in order — see CANDIDATES.md.
Winner D 6–0; runner-up G (yesterday's standup ate today's) 5–1;
second backup B (out-of-office self-on) 4–2. The meta-excuse draft
finished 0–6: it fails criterion 2, it does not sound like something
a person would really say to their team.

## Reference-opponent check

Beats lufiaq's reply-all/chair line, sakib-abdullah's spam-filter line
and yihow1337's boiler line on criterion 1 (none is standup-specific);
honest note: the spam filter's self-upholding turn may take criterion 2
by a hair, but criterion 1 decides first. The line copies no winner:
no reply-all, no spam filter, no boiler, no chair.

## Determinism

`main.py` holds the line as a constant and copies it out. Three local
runs wrote byte-identical entry.txt, sha256
b89f1d12e9446bd97c02c2a2d4c3dcc7759359ed0600a1c5f24c81709a2bb195,
unchanged after the verify-after-write edit.
