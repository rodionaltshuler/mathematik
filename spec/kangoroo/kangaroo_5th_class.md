Create preparation materials for 'Känguru der Mathematik in Deutschland' competition for 5th class.
Assume excellent understanding of standard german school program, focus on advanced topics.
Preparation materials should reflect closely exercises from previous years.
Should be interaktive for kids.

Implementation approach (same as previous topic):
- 1 standalone html page for local run in browser
- language: german
- no backend, no build tools required

Game requirements:
- multiple choice training game with timer
- 12 tasks per round
- random selection from a larger task pool
- task style: anspruchsvolle Känguru-nahe Knobelaufgaben for Klasse 5
- after each answer: immediate feedback with short explanation
- extend task pool significantly in both quantity and variety
- include mixed categories (e.g. Zahlentheorie, Kombinatorik, Geometrie, Muster, Logik, Wahrscheinlichkeit, Zeit/Groessen)
- include this Känguru page in `index.html` topic selection

Gamification:
- score based on correctness + time
- ask for player name at round end
- session leaderboard (browser session only)
- show ranking with name, correct answers, time, points

UX/UI requirements:
- apply clear visual hierarchy for actions (different button colors by function)
- keep dangerous/terminal actions visually separated (e.g. finish/end)
- improve spacing, focus states, and readability for desktop and mobile
- include a visible button/link `Zur Themenauswahl` on each exercise page to return to `index.html`
