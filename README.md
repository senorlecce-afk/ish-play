# Ish — trivia, more or less

The playable game website. Up to 8 players: one hosts a lobby with a 4-letter code, friends join from their own phone or laptop. Nothing to install and no accounts.

Players connect browser to browser with PeerJS (WebRTC), so there is no game server: the host's browser runs the game. PeerJS's free public server only introduces the browsers to each other.

The source lives in the `play/` folder of the ish-trivia repo; this repo is just what gets hosted.

## Put it online with GitHub Pages

1. Settings → General → Danger Zone → Change visibility → Public. (GitHub Pages is free for public repos.)
2. Settings → Pages → Build and deployment: Source "Deploy from a branch", Branch `main`, folder `/ (root)` → Save.
3. After a minute the game is at https://senorlecce-afk.github.io/ish-play/
