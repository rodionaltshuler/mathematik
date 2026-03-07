
Create a game for a kid in 5th class of german school
Target is to practice math, specifically the approach outlined and examples on the page:
![Page 162 photo](162_erweitern_und_kuerzen.jpg)

Task should have same form (divider, placement of known and unknown digits) as in the book
Tasks in the game should include all topics that tasks on the page cover, not only 'erweitern und kuerzen'

Gamification:
Give 10 examples and show result
Keep for a session highscore (correctness and time), ask to enter name and show name in the leaderboard after the round

Language: german

Architecture:
1. html page for local run

Navigation extension:
- button "Zurueck" and button "Weiter" to move between tasks
- button "Fertig" to finish round early before all 10 tasks

UX/UI requirements:
- apply clear visual hierarchy for actions (different button colors by function)
- keep dangerous/terminal actions visually separated (e.g. finish/end)
- improve spacing, focus states, and readability for desktop and mobile
- include a visible button/link `Zur Themenauswahl` on each exercise page to return to `index.html`
