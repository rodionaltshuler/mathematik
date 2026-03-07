Create a game for kids in 5th class of a german school in Brandenburg.
Topic for this file: Dezimalzahlen.

Scope:
- This is one-topic-per-file delivery.
- Continue with other remaining topics in follow-up files.

Learning goals:
- Dezimalzahlen vergleichen (<, >, =)
- Addieren und Subtrahieren von Dezimalzahlen
- Rechnen mit *10 und *100
- Stellenwert erkennen (Zehntel, Hundertstel)

Game requirements:
- 10 tasks per round
- random selection from a larger task pool
- immediate feedback after each task with the correct result
- button "Zurueck" and button "Weiter" to move between tasks
- button "Fertig" to finish round early before all 10 tasks

Gamification:
- score based on correctness + time
- ask for player name at round end
- session leaderboard (browser session only)
- show ranking with name, correct answers, time, points

Language:
- german

Architecture:
- 1 standalone html page for local run in browser
- no backend, no build tools required

UX/UI requirements:
- apply clear visual hierarchy for actions (different button colors by function)
- keep dangerous/terminal actions visually separated (e.g. finish/end)
- improve spacing, focus states, and readability for desktop and mobile
- include a visible button/link `Zur Themenauswahl` on each exercise page to return to `index.html`
