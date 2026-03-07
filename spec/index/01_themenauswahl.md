Create an index page for local browser run that allows choosing a topic.

Requirements:
- show all Klasse-5 topic pages as clickable entries
- each entry opens the corresponding standalone html exercise page
- include short instruction that each topic supports:
- `Zurueck` and `Weiter` navigation between tasks
- `Fertig` to end a round early

Language:
- german

Architecture:
- 1 standalone html page (`index.html`)
- no backend, no build tools required

UX/UI requirements:
- apply clear visual hierarchy for actions (different button colors by function)
- keep dangerous/terminal actions visually separated (e.g. finish/end)
- improve spacing, focus states, and readability for desktop and mobile
