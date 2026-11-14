# For Tools

Crew Tools answers HTTP requests under `/crew/` when a mod that serves HTTP, such as [LunarLink](https://swheettaos.github.io/lunarlink/), passes requests on to plugins: its plugin
class has a public `string HandleHttp(string method, string path, NameValueCollection query, string body)` and lists
its requests in `string[] HttpHelp()`. Without such a mod nothing calls them. Reads are GET; changes are POST, and
each change does exactly what the CREW TOOLS window's button does.

| Request | What it does |
|---|---|
| `GET /crew/players` | Everyone known: id (Steam id, as text), name, online, banned, switches, trusted, passes, spent and left of the cap |
| `GET /crew/now` | Who's in the game now, where, and the protected base they're in |
| `GET /crew/catches?lines=40` | Unanswered cheating popups, money held for buildings, and the cheats log's last lines |
| `GET /crew/settings` | Protected bases and their sizes, the spending cap, cleanup, welcome, server name, new-player switches |
| `POST /crew/players/modify?id=` | build\|demolish\|sell\|shop\|capsules=0\|1, trust=0\|1, pass=<Base>&passOn=0\|1, resetSpending=1, restrict=1, defaults=1 |
| `POST /crew/players/remove?id=&ban=1` | Kick, or ban (what they built is removed and refunded) |
| `POST /crew/players/unban?id=` | Unban: they can join again |
| `POST /crew/settings/modify` | zone=<Base>&on=0\|1, zone=<Base>&metres=N, cap=N, name=, cleanup=0\|1, cleanupMinutes=N |
| `POST /crew/cleanup` | The loose-capsule cleanup in one minute (its warning goes to crew chat now) |

It can also be reloaded in place by a mod loader that reloads plugins while the game runs, such as LunarLink ([[With LunarLink]]): `Tools` (`Plugin.cs`)
starts and stops as one piece and hands what is in flight (each crew-mate's spending in the last 30 minutes, building
money held for its building, a ban reclaim in progress, cheating popups not answered yet) to its next start.
