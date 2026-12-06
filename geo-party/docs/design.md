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
- Setup that needs a server the family has to run or pay for.

## Constraints

- Imagery comes from **Google Street View via the Maps JavaScript API with the
  user's own API key** (chosen by the user — option B). Needs a Google Cloud
  project with billing enabled; family volume stays inside Google's free
  monthly usage.
- No backend. Static files only, hosted on GitHub Pages (free).
- The TV usually has no browser of its own; the host screen is opened on a
  laptop/iPad and shown on the TV with AirPlay/HDMI/casting. That device is
  the host and is not a player; players use their own phones.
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
| **1 (picked)** | **Peer-to-peer (WebRTC via PeerJS's free public broker); the TV page is the authority** | No server to run; relies on a free third-party broker for the initial handshake and on phones reaching the TV (fine on home Wi-Fi) |
| 2 | Small Node/WebSocket server | Most robust, but someone has to host and pay for it |
| 3 | Firebase Realtime DB | Robust, but a second Google setup step and account for the family |

## Decided design

### Pages

- `index.html` — landing: "Host on this screen" or "Join a game" (enter code).
- `host.html` — the TV screen.
- `play.html?room=ABCD` — the phone screen. The QR on the TV encodes this URL.

### API key

- Entered once on the host screen (settings panel), saved in the host
  browser's localStorage. Never committed to the repo.
- Sent to each phone when it joins, so phones can load the Maps JS API.
- Setup notes in the README tell the user to restrict the key to their
  GitHub Pages domain (HTTP referrer restriction) and to the Maps JavaScript
  API, so a leaked key is useless elsewhere.

### Networking

- Host creates a PeerJS peer with id `geoparty-<CODE>` (4 uppercase letters,
  no ambiguous letters). Phones connect to that id.
- All game state lives on the host. Phones send intents (`join`, `guess`,
  `start`, `next`); host broadcasts state snapshots tailored per recipient so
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

### Tech

Plain HTML/CSS/ES modules, no build step. PeerJS and a QR library from a CDN.
Game logic (scoring, distance, state transitions, per-player redaction) lives
in plain modules with no browser dependencies, unit-tested with `node --test`.

### Location in the repo

`geo-party/` in the user's profile repo, served at
`https://ridhwanafandi.github.io/RidhwanAfandi/geo-party/` once GitHub Pages
is enabled for the repo.

## Left to the builder

Exact visual styling, colour palette, animations, the region weighting table,
how many location retries, reconnect timing, file/module layout.
