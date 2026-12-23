# kalshi-bot-status

Live headline numbers from a **paper-trading** (fake money) bot that tests a
fair-value model on Kalshi's hourly Bitcoin markets. No real trades are placed.

[`status.json`](status.json) is refreshed after each test block (about every 2 hours
while the bot is running). Raw link for apps and dashboards:

```
https://raw.githubusercontent.com/jorgepazramos2007-collab/kalshi-bot-status/main/status.json
```

| Field | Meaning |
|---|---|
| `balance` | Fake balance: starting balance plus profit/loss of finished bets |
| `net_after_fees` | Profit or loss since `test_started`, after Kalshi's fees |
| `wins` / `finished` | Bets won out of bets settled |
| `open_bets`, `open_cost` | Bets still waiting to settle, and what they cost |
| `updated` | When this file was last written (UTC) |
| `recent_bets` | The last 10 bets, newest first |

[`trades.csv`](trades.csv) lists every paper bet (one row each, times in Unix seconds).
