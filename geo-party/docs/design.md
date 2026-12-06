# GeoParty — design

A family, couch-play take on "guess where you are from Street View".
The TV is the shared host screen; every player uses their own phone to look
around a Street View scene and drop a pin on a map.

## Intent

For family game nights. Joining has to be fast (scan a code, type a name),
nobody needs an account, and it has to be understandable for non-gamers.
Today the closest option (GeoGuessr Party mode plus screen mirroring) still
puts the real game on each device and the TV is just a mirror; there is no
"TV hosts, phones play" version.

## Goals

- TV (host screen) shows: room code + QR to join, the lobby of joined players,
  the current round's Street View scene, a countdown, and which players have
  locked in a guess.
- Each phone shows the same Street View scene, lets the player look around and
  move, open a map, place a pin, and lock it in.
- **Nothing about where people guessed, or the real location, is shown on the
  TV or on any phone until the round ends.** During the round the TV shows only
  "✓ guessed / … thinking" per player.
- A round ends when every connected player has locked in, or the timer runs out.
- At round end the TV reveals the real location, every player's pin, a line
  from each pin to the answer, distances, and points for the round, then the
  running scoreboard. Each phone shows that player's own distance and points.
- After the last round: final standings / winner screen on the TV, "play again"
  keeps the same players.

## Non-goals (v1)

- Accounts, online matchmaking, playing with people outside the room (it may
  work over the internet, but it is not designed or tested for that).
- Country/region-only map packs, custom maps, challenge links, teams.
- Native apps. It is a website.

## Anti-goals

- Anything that leaks the answer before the reveal: road labels, address
  boxes, "view on Google Maps" links, other players' pins.
- Setup that needs paid hosting or anything outside the home network
  (other than Google's imagery).

## Constraints

- Imagery comes from **Google Street View via the Maps JavaScript API with the
  user's own API key** (chosen by the user — option B). Needs a Google Cloud
  project with billing enabled; family volume stays inside Google's free
  monthly usage.
- **Self-hosted on the home LAN over HTTPS** (user's requirement). One small
  Node.js server on a home PC serves the pages and runs the game.
- Must run **natively on Windows Home** and on **Linux (incl. WSL)** with the
  same commands. No Docker, no admin rights needed to run.
- The host screen is a browser on that PC (or any device on the LAN) shown on
  the TV (HDMI/casting). It is a display, not a player; players use phones.
- Phones join by scanning a QR code on the TV.
- HTTPS uses a self-signed certificate generated on first run. Each phone sees
  a one-time "not private / not secure" browser warning that has to be tapped
  through (accepted trade-off; installing a trusted local CA on every phone is
  more hassle for a family).
- Phones are portrait, touch, mixed iOS/Android, current Safari/Chrome.

## Approaches considered

| | Approach | Trade-off |
|---|---|---|
| A | Keyless Google Street View embed + hand-picked ~150 locations | Zero setup, but unofficial and repeats locations |
| **B (picked)** | **Maps JavaScript API with the user's key, random locations worldwide** | Real random coverage and an official, reliable player; one-time Google Cloud setup |
| C | Mapillary (free key, no card) | Patchy crowd-sourced imagery, clunky navigation |

User picked B.

How phones talk to the TV:

| | Approach | Trade-off |
|---|---|---|
| 1 | Peer-to-peer (WebRTC via PeerJS's public broker), TV page is the authority | No server, but depends on a third-party broker |
| **2 (picked)** | **Node.js HTTPS + WebSocket server on the home PC; the server is the authority** | Follows from the user's "host it on the LAN" requirement; most robust, TV page can reload without losing the game |
| 3 | Firebase Realtime DB | Cloud dependency and a second Google setup step |

## Decided design

### Pages

One game per server, so no room codes.

- `/` — the phone screen (join + play). The QR on the TV encodes
  `https://<PC's LAN IP>:<port>/`.
- `/tv` — the TV screen. The server prints this URL on start and opens it in
  the default browser.

### API key

- Stored in a local config file on the PC (`config.json`, git-ignored),
  created on first run by prompting in the terminal. Never committed.
- The server hands it to the TV page and phones so they can load the Maps JS
  API.
- README tells the user to restrict the key to the Maps JavaScript API and to
  set a daily quota cap in Google Cloud, since LAN IPs make referrer
  restrictions unreliable.

### Networking

- WebSocket over the same HTTPS port. The server holds all game state;
  the TV and phones send intents (`join`, `draft`, `lock`, `start`, `next`,
  `settings`); the server sends state snapshots tailored per recipient so
  that other players' guesses and the answer are **never sent to a phone
  before the reveal** (not just hidden in the UI).
- Each phone keeps a player id in localStorage; reconnecting with the same id
  (refresh, phone locked) restores the player and score.
- *(Builder's call)* The secrecy bar is "no accidental peeking", not
  "cheat-proof". With the official Maps JS API, a phone that loads a panorama
  receives its coordinates from Google, so a player poking in developer tools
  could find the answer. That is accepted for a family game and noted in the
  README.

### Round flow

1. Host picks a location (see below), stores the panorama id + true lat/lng.
2. Host broadcasts `round` with panorama id, starting heading, round number,
   deadline. (Not the lat/lng.)
3. Phones load the panorama by id; player explores, opens the map, places a
   pin, presses "Lock in". A locked guess cannot be changed.
4. Round ends when all connected players locked in, or time is up. *(Builder's
   call)* A pin that was placed but not locked in when time runs out still
   counts, so phones send their draft pin to the host as it moves (the host
   keeps drafts private like locked guesses). Players with no pin at all
   score 0.
5. Host computes distance (haversine) and points, then reveals.
6. "Next round" can be pressed on the host screen **or** by the captain
   (first player who joined) on their phone, because the host device may be
   across the room.

### Location picking

- The TV page picks locations (StreetViewService runs in the browser with the
  same key) and hands the panorama to the server; the server never calls
  Google itself.
- Pick a random point, weighted toward land with good Street View coverage
  (a list of regional bounding boxes with weights), and ask
  `StreetViewService.getPanorama` for the nearest official Google outdoor
  panorama within a large radius. Retry on failure (cap the attempts).
- Pre-fetch the next round's location while the current round is played so
  there is no waiting between rounds.
- Exclude user-uploaded photospheres (source = Google, outdoor only).

### Hiding the answer in Street View

Panorama options: no address control, no road labels, no fullscreen link out,
no "view on Google Maps"/full-screen control, no motion-tracking prompt.
Moving along roads is allowed by default.

### Scoring

`points = round(5000 * exp(-km / 2000))`, so a perfect guess is 5000 and
about 2,000 km away is ~1,840. Distances under 50 m count as perfect.

### Host settings (lobby)

- Rounds: 3 / **5** / 10
- Time per round: 30 / 60 / **90** / 120 seconds / no limit
- Movement: **move allowed** / look-around only (no moving)

### Look and feel

Big, high-contrast type on the TV for reading from the couch; phone UI is
mostly full-screen Street View with one large "Guess" button that slides up a
map. Each player gets a colour used for their pin and on the scoreboard.

### Running it

- Requires Node.js LTS (Windows installer, or `apt`/nvm on Linux/WSL).
- `npm install` once, then `npm start`. On Windows a `start.bat` does both, so
  it can be double-clicked.
- On start the server: creates `config.json` if missing (asks for the key),
  generates a self-signed cert for `localhost` + the PC's LAN IPs if missing,
  listens on `0.0.0.0:8443` (port configurable), prints the phone URL and the
  TV URL, and opens the TV page.
- Windows will show a firewall prompt the first time: allow on Private
  networks. README covers this.
- **WSL note:** WSL2 sits behind its own virtual network, so phones can't
  reach it by default. README explains the two fixes (Windows 11 "mirrored"
  networking in `.wslconfig`, or a `netsh portproxy` rule) and recommends
  running natively on Windows instead. The server detects WSL and warns.
- LAN IP for the QR: the server picks the most likely home-network address
  (private ranges, skipping virtual adapters), and the TV page lets you
  switch if it guessed wrong.

### Tech

Node.js server (ES modules) using `ws` for WebSockets, `selfsigned` for the
certificate and `qrcode` for the QR image; all assets served locally except
Google Maps. Front end is plain HTML/CSS/JS, no build step. Game logic
(scoring, distance, state transitions, per-player redaction) lives in plain
modules unit-tested with `node --test`.

### Location in the repo

`geo-party/` in the user's profile repo.

## Left to the builder

Exact visual styling, colour palette, animations, the region weighting table,
how many location retries, reconnect timing, file/module layout.
