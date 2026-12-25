# For Tools

Crew Tools answers HTTP requests under `/crew/` when a mod that serves HTTP, such as [LunarLink](https://swheettaos.github.io/lunarlink/), passes requests on to plugins: its plugin
class has a public `string HandleHttp(string method, string path, NameValueCollection query, string body)` and lists
its requests in `string[] HttpHelp()`. Without such a mod nothing calls them. Reads are GET; changes are POST, and
each change does exactly what the CREW TOOLS window's button does.

The searchable version of this page is the [API page](https://swheettaos.github.io/crewtools/api.html).

Through [LunarLink](https://swheettaos.github.io/lunarlink/) these answer on `http://127.0.0.1:8765/`, and a `POST` (a
change) needs its `allow-writes` file. `id` is a player's Steam ID, as `/crew/players` lists it (as text). Every answer
is JSON; a refused change answers `{"ok": false, "reason": "..."}`.

```bash
A=127.0.0.1:8765
```

| Request | What it does |
|---|---|
| **Players** | |
| [`GET /crew/players`](#get-crewplayers) | Everyone known: id (Steam id, as text), name, online, banned, switches, trusted, passes, spent and left of the cap |
| [`POST /crew/players/modify`](#post-crewplayersmodify) | build\|demolish\|sell\|shop\|capsules=0\|1, trust=0\|1, pass=<Base>&passOn=0\|1, resetSpending=1, restrict=1, defaults=1 |
| [`POST /crew/players/remove`](#post-crewplayersremove) | Kick, or ban (what they built is removed and refunded) |
| [`POST /crew/players/unban`](#post-crewplayersunban) | Unban: they can join again |
| **In the game** | |
| [`GET /crew/now`](#get-crewnow) | Who's in the game now, where, and the protected base they're in |
| [`GET /crew/catches`](#get-crewcatches) | Unanswered cheating popups, money held for buildings, and the cheats log's last lines |
| **Settings** | |
| [`GET /crew/settings`](#get-crewsettings) | Protected bases and their sizes, the spending cap, cleanup, welcome, server name, new-player switches |
| [`POST /crew/settings/modify`](#post-crewsettingsmodify) | zone=<Base>&on=0\|1, zone=<Base>&metres=N, cap=N, name=, cleanup=0\|1, cleanupMinutes=N |
| [`POST /crew/cleanup`](#post-crewcleanup) | The cleanup of loose capsules and recovery boxes in one minute (its warning goes to crew chat now) |

## Players

### `GET /crew/players`

Everyone Crew Tools knows: online or not, banned, trusted, their eleven switches, their base passes, and how much of the 30-minute spending cap they've spent and have left.

**What it's for:** The roster behind any tool: a host dashboard, a script that finds who's close to the cap, or the `id` you need for every change.

**Example**

```http
GET /crew/players
```

**Answer**

```json
{"cap": 100000, "players": [{"id": "76561190000000001", "name": "Crewmate", "online": true, "trusted": false, "banned": false,
  "switches": {"build": true, "demolish": false, "sell": true, "shop": true, "capsules": true, "drive": true, "configure": true, "take": true, "supply": true, "research": true, "creative": true},
  "passes": ["North"], "spent": 12500, "left": 87500}]}
```

**Notes**

- `id` is the player's Steam ID as text (it doesn't fit a JSON number).
- `left` is `null` for a trusted player: no cap.

### `POST /crew/players/modify`

Change a player, exactly as the Players tab's buttons do: their switches, trust, base passes, spending, or all switches off. Several changes can go in one request.

**What it's for:** A moderation script (restrict someone the moment they're caught), giving a friend a pass for an event, or resetting a builder's cap after a big planned build.

Changes the game: needs the `allow-writes` file of the mod serving it.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | Steam ID | - | The player, as `/crew/players` lists them |
| `build, demolish, sell, shop, capsules, drive, configure, take, supply, research, creative` | 0\|1 | - | Switch one permission off or on |
| `trust` | 0\|1 | - | Trusted players have no spending cap |
| `pass, passOn` | Base, 0\|1 | passOn=1 | Let them work in a protected base (North, South, East or West), or take it back |
| `resetSpending` | 1 | - | Give them their full 30-minute cap again |
| `restrict` | 1 | - | Every switch off |
| `defaults` | 1 | - | Back to the new-player switches |

**Example**

```http
POST /crew/players/modify?id=76561190000000001&pass=South&passOn=1&trust=1
```

**Answer**

```json
{"ok": true, "done": ["trusted", "South pass given"],
 "player": {"id": "76561190000000001", "name": "Crewmate", "online": true, "trusted": true, "banned": false,
  "switches": {"build": true, "demolish": false, "sell": true, "shop": true, "capsules": true, "drive": true, "configure": true, "take": true, "supply": true, "research": true, "creative": true},
  "passes": ["North", "South"], "spent": 12500, "left": null}}
```

**Errors**

- `{"ok":false,"reason":"id= is required"}`
- `"reason": "pass= is one of North, South, East, West"`

### `POST /crew/players/remove`

Kick a player (they can rejoin), or with `ban=1` ban them: everything they built is removed and refunded to the team, a piece at a time, and their vehicles refunded with every upgrade.

**What it's for:** Acting on a catch from a tool, or a script that bans on a confirmed cheat.

Changes the game: needs the `allow-writes` file of the mod serving it.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | Steam ID | - | The player |
| `ban` | 1 | kick | `1`: ban instead of kick |

**Example**

```http
POST /crew/players/remove?id=76561190000000002&ban=1
```

**Answer**

```json
{"ok": true, "done": "banned (what they built is being removed and refunded)"}
```

**Errors**

- `"reason": "only while you host a game"`
- `"reason": "<name> isn't in the game right now"`

### `POST /crew/players/unban`

Unban a player: they can join again.

**What it's for:** Undoing a ban from a tool, for example after a false catch you've checked in the logs.

Changes the game: needs the `allow-writes` file of the mod serving it.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | Steam ID | - | The banned player |

**Example**

```http
POST /crew/players/unban?id=76561190000000002
```

**Answer**

```json
{"ok": true, "done": "unbanned: they can join again"}
```

**Errors**

- `"reason": "<name> isn't banned"`

## In the game

### `GET /crew/now`

Who's in the game right now, where they are, and the protected base they're standing in, if any.

**What it's for:** A live overlay or map of your crew, or a script that reacts when someone walks into a base.

**Example**

```http
GET /crew/now
```

**Answer**

```json
{"hosting": true, "players": [{"id": "76561190000000001", "name": "Crewmate", "pos": [12.4, 1993.1, -5.2], "protectedBase": "South"}]}
```

### `GET /crew/catches`

Cheating popups waiting for your answer, and the last lines of `CrewPermissions.cheats.log`.

**What it's for:** A moderation tool: see catches without opening the game's window, and decide on them from a script or a phone.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `lines` | int | 40 | How many lines of the cheats log to include |

**Example**

```http
GET /crew/catches?lines=5
```

**Answer**

```json
{"popups": [{"id": "76561190000000002", "name": "Speedy", "what": "cheat watch: moved at 48 m/s on foot (most 30)", "count": 1, "decided": false}],
 "log": ["... Speedy (76561190000000002): cheat watch: moved at 48 m/s on foot (most 30) ..."]}
```

**Notes**

- `what` is the reason as the popup shows it: a kilogram catch such as "sent selling dust of -50 kg", or a cheat watch catch starting "cheat watch: ".

## Settings

### `GET /crew/settings`

The protected bases and their sizes, the spending cap, the cleanup, the welcome message, the server name, and what new players start with.

**What it's for:** Read the current rules before changing them, or show them on a dashboard.

**Example**

```http
GET /crew/settings
```

**Answer**

```json
{"zones": {"North": {"on": false, "metres": 150}, "South": {"on": true, "metres": 150}, "East": {"on": false, "metres": 150}, "West": {"on": false, "metres": 150}},
 "cap": 100000, "cleanup": true, "cleanupMinutes": 30, "welcome": true, "welcomeText": "Welcome to {server}, @{name}!",
 "name": "My Crew", "newPlayers": {"build": true, "demolish": false, "sell": true, "shop": true, "capsules": true, "drive": true, "configure": true, "take": true, "supply": true, "research": true, "creative": true}}
```

### `POST /crew/settings/modify`

Change a rule, as the Bases, Rules and Server tabs do. Several changes can go in one request.

**What it's for:** Switching rules by time or event: open a base for a build party and protect it again after, raise the cap for a planned build, rename the server for the evening.

Changes the game: needs the `allow-writes` file of the mod serving it.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `zone, on` | Base, 0\|1 | - | Protect a base (North, South, East or West), or open it |
| `zone, metres` | Base, number | - | Its radius round the station |
| `cap` | number | - | The spending cap per 30 minutes |
| `name` | text | - | Your server name |
| `cleanup` | 0\|1 | - | The cleanup of loose capsules and recovery boxes on or off |
| `cleanupMinutes` | number | - | How often it runs |

**Example**

```http
POST /crew/settings/modify?zone=North&on=1&metres=200
```

**Answer**

```json
{"ok": true, "done": ["North protected on", "North zone 200 m"]}
```

**Errors**

- `"reason": "zone= is one of North, South, East, West"`

### `POST /crew/cleanup`

Start the cleanup of loose capsules and recovery boxes in one minute; its warning goes to crew chat now.

**What it's for:** Tidying the world before you save or before an event, without waiting for the timer.

Changes the game: needs the `allow-writes` file of the mod serving it.

**Example**

```http
POST /crew/cleanup
```

**Answer**

```json
{"ok": true, "done": "cleanup in 1 minute; the warning is in crew chat now"}
```

**Errors**

- `"reason": "the cleanup is off (settings: cleanup=1)"`

## Recipes

**A moderation watcher.** Every few seconds, `GET /crew/catches`; when `popups` has one that isn't `decided`, look at
`what` (the reason, as the popup shows it: a kilogram catch like "sent selling dust of -50 kg", or a cheat watch catch
like "cheat watch: moved at 48 m/s on foot (most 30)") and either ban (`POST /crew/players/remove?id=&ban=1`) or restrict (`POST /crew/players/modify?id=&restrict=1`)
and look later.

```python
import json, time, urllib.request
A = "http://127.0.0.1:8765"
get = lambda p: json.load(urllib.request.urlopen(A + p))
post = lambda p: json.load(urllib.request.urlopen(urllib.request.Request(A + p, data=b"", method="POST")))
while True:
    for c in get("/crew/catches?lines=0")["popups"]:
        if not c["decided"] and c["what"].startswith("cheat watch: moved at"):     # a speed catch
            print("restricting", c["name"], post(f"/crew/players/modify?id={c['id']}&restrict=1"))
    time.sleep(5)
```

**A crew overlay.** `GET /crew/now` for who's on and where, `GET /crew/players` for each one's `left` of the cap: show
"Crewmate: $87,500 left, in South".

**A build party in a protected base.** `POST /crew/settings/modify?zone=South&on=0` to open it, or give each guest
`pass=South&passOn=1`; raise the cap with `cap=500000`; put everything back after.

**Before saving.** `POST /crew/cleanup`, wait the minute, then save.

It can also be reloaded in place by a mod loader that reloads plugins while the game runs, such as LunarLink ([[With LunarLink]]): `Tools` (`Plugin.cs`)
starts and stops as one piece and hands what is in flight (each crew-mate's spending in the last 30 minutes, building
money held for its building, a ban reclaim in progress, cheating popups not answered yet) to its next start.
