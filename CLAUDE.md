# awesome-chatgpt-prompts

Prompt-Sammlung (`README.md`, `prompts.csv`), Jekyll-Seite und Gemini-Bridge (`scripts/gemini-bridge/`).

- Bridge testen (Node 22, ohne Key): `node .claude/skills/run-gemini-bridge/driver.mjs smoke`
- Neue Prompts gehören in `README.md` **und** `prompts.csv`.
- CI-Regeln für `prompts.csv`: Header `act,prompt`, genau 2 nicht leere Spalten, LF, kein BOM, keine Leerzeichen am Zeilenende.
