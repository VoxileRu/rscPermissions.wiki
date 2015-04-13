Plugin allows to setup limited access on the server depending on free slot count. Let's look at formulas:
> S — total number of slots available on the server (set in server.properties).

> B — number of busy slots (= current number of online players)

> F = S - B — number of free slots.

There are several limits can be set in `config.yml`, e.g.:
* premium: 25
* administrators: 5

This means that players with permission `rscp.limits.premium` will be able when F is between 25 and 5. When F is equal or less then 5, only players with `rscp.limits.administrators` can join the game.