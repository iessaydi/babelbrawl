# Babel Brawl

Team trivia where everyone plays in their own language: English, Türkçe, العربية, Français, Español.

- One self-contained `index.html`, no build step
- 34 categories: 438 hand-written questions in all five languages, plus thousands of online questions from Open Trivia DB and The Trivia API, fetched fresh each game and translated into each player's language
- Online questions avoid repeats (Open Trivia DB session token + a remembered list of seen questions)
- Typed answers checked across all five languages, confidence points, power cards, up to 4 teams
- Online rooms relay through public MQTT brokers over secure WebSockets (EMQX, HiveMQ, Mosquitto), so phones don't need a direct connection. If none is reachable, the room still opens on that one device.

## Run
Publish with GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root, then share the link.
Local broker testing: `index.html?broker=ws://localhost:9001`

## Credits
Extra questions: [Open Trivia DB](https://opentdb.com) (CC BY-SA 4.0) and [The Trivia API](https://the-trivia-api.com).
