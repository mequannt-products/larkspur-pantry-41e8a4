# Larkspur Pantry: larkspur-pantry-41e8a4

Built by the TRP2 delivery harness from `mold.json` (version 2).
Kit/harness: agent-runtime. The app serves `GET /health` and `POST /deliver` on `$PORT`.

- `mold.json`: what the app does, its rules with sources, defaults marked, decisions with reasons.
- `issues/`: the issues the harness opened; every commit names one.
- `app/`: the code. `lib/`: the shared world client and store.
