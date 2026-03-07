# Mathe-Training Klasse 5 (Brandenburg)

Sammlung von interaktiven, lokalen HTML-Trainingsseiten fuer Mathematik (Klasse 5) inklusive Känguru-Vorbereitung.

## Start
1. `index.html` im Browser oeffnen.
2. Thema auswaehlen.
3. Runde spielen.

## Inhalte (HTML-Seiten)
- `index.html` (Themenauswahl)
- `natuerliche_zahlen.html`
- `teilbarkeit_und_primzahlen.html`
- `erweitern_und_kuerzen.html`
- `dezimalzahlen.html`
- `groessen_und_messen.html`
- `raum_und_form.html`
- `gleichungen_und_funktionen.html`
- `daten_und_zufall.html`
- `kangaroo_5th_class.html`

## Spiel-/UX-Features
- Sofort-Feedback nach jeder Antwort
- Zeit + Punkte + Session-Highscore
- Navigation in Aufgaben: `Zurueck`, `Weiter`
- Runde vorzeitig beenden: `Fertig`
- Rueckkehr zur Themenauswahl: `Zur Themenauswahl`

## Architektur
- Nur statische Dateien (HTML/CSS/JS)
- Kein Backend, kein Build-Prozess
- Leaderboard in Browser-Session (`sessionStorage`)

## Spezifikationen
- Themenbezogene Specs: `spec/<topic>/01_*.md`
- Index-Spec: `spec/index/01_themenauswahl.md`
- Cross-cutting Anforderungen: `spec/shared/00_cross_cutting_requirements.md`
