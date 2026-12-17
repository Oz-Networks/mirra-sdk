# Template: Crypto trading desk

**Prototype.** This template turns the space into a trading desk: the Home
dashboard shows what is trending today, a report page graphs it, and cards are
prospective trades that move from an idea to a closed position. It is enough
to work and to show the idea. It is not trading software: it never places a
trade, and its market data comes from free public feeds that can lag or break.

Function has no CoinGecko or pump.fun integration. A scheduled flow fetches
their public HTTP APIs and writes the results into data collections, which feed
the dashboard and the report page. Say that plainly in your report.

## Who it is for

- One trader, or a small desk of two to five, mostly on Solana and the big
  coins.
- They want one screen each morning: what is moving, what is new, and where
  their own trades stand.

## Questions to ask

1. Which chains and coins do you watch? Any token addresses to track closely?
2. Do you trade new launches (pump.fun), the large caps, or both?
3. How do you decide to enter a trade? (This becomes the card template.)
4. Do you want a push when something new enters the top of the trending list?
5. Do you have a CoinGecko API key? (Optional. Without one the free limit is
   low, so the flow runs every 30 minutes, not every minute.)

## Spaces

One space, named for the desk ("Morning desk", or the fund's name).

## Board columns

| Column | Group | Means |
|---|---|---|
| Watching | Not started | A token worth a look. Flows propose cards here. |
| Thesis | Not started | Someone wrote why it could work, with an entry and an exit. |
| In trade | Started | A position is open. |
| Closed | Finished | Exited. The closeout says the result. |
| Passed | Finished | Decided against it. The closeout says why. |

Set them with `items updateBoardSettings` (step a of the skill), sending the
whole list. On a space that still has the default columns, rename rather than
replace, so any cards already there stay put: Todo (key `todo`) becomes
Watching, In progress (`in_progress`) becomes In trade, Done (`done`) becomes
Closed. Add Thesis (`unstarted`) after Watching and Passed (`finished`) at the
end, with no `key`. Blocked (`blocked`) has no place here: leave it out only
when it holds no cards or your human agreed, since its cards move to In trade.
Groups go over as `unstarted`, `started` and `finished`.

A card is one prospective trade, titled for humans: "Buy SOL if it holds 140",
"Look at the new BONK pair". Its notes hold the thesis, the entry, and the
exit plan.

## Starter epics

**Build the morning desk**
- purpose: One screen that shows what is moving today and where our trades
  stand.
- outline: Trending feed from CoinGecko. New launches from pump.fun. Watchlist
  prices for our own tokens. Trades log with results. Push when something new
  enters the top three.
- launch: `{ plan: "none", reason: "Internal desk" }`.

**Write down how we trade**
- outline: Entry rules. Exit rules. Position size limits. What makes us pass.
- launch: `{ plan: "none", reason: "Internal process" }`.
- When the human answers question 3, save the rules as a team procedure with
  `skills updateSkill` only if they ask; otherwise keep them as the epic's
  outline.

## Brand voice

Most desks never post. Fill only Who reads us ("the desk itself") and Words:
numbers with units and a time ("SOL up 6% in 24 hours, 9:00 UTC"), no price
predictions, no "to the moon", no financial advice wording. If the desk does
post publicly, ask for their past posts before writing Examples.

## Data collections

**Trending tokens** (`trending_tokens`): one row per CoinGecko trending coin
per fetch. CoinGecko only, so the report's charts never mix in pump.fun rows.

| Field | Type |
|---|---|
| symbol | string |
| name | string |
| rank | number (1 is the top of the trending list) |
| priceUsd | number |
| change24h | number |
| marketCap | string (as the feed formats it, e.g. "$892,112,076,135") |
| fetchedAt | date |

**New launches** (`pumpfun_tokens`): one row per pump.fun launch per fetch.
Only when the pump.fun feed answered (see the flow).

| Field | Type |
|---|---|
| symbol | string |
| name | string |
| address | string |
| fetchedAt | date |

**Trades** (`trades`): one row per trade the desk takes.

| Field | Type |
|---|---|
| symbol | string |
| side | string (long, short) |
| entryPrice | number |
| exitPrice | number |
| size | number |
| status | string (open, closed) |
| cardKey | string |
| openedAt | date |
| closedAt | date |
| resultUsd | number |

Seed `trending_tokens` and `pumpfun_tokens` by running the flow once. Seed
`trades` only from trades the human gives you. Never invent a trade.

## Dashboards

**Today's market** (icon `trending-up-outline`), slice `wide` with headline
`coingecko-trending` and tiles `pumpfun-new`, `open-trades`, `top-mover`:

- `coingecko-trending`: list, the top seven trending coins, each row
  "SYMBOL  $price" with "+x.x% 24h" as secondary text, status `ok` when up and
  `warn` when down.
- `pumpfun-new`: list, the newest launches in `pumpfun_tokens`.
- `top-mover`: stat, the biggest 24 hour change in the trending list.
- `open-trades`: stat, rows in `trades` with status open.
- `watch-<symbol>` (for example `watch-sol`, `watch-bonk`): one `sparkline`
  widget per watched token, each with its own widgetId, from that token's last
  48 `trending_tokens` prices, or from `crypto getPrice` (below).

Set `staleAfterSeconds: 3600` on the market widgets, so a broken feed shows as
stale instead of looking current.

## Report page with graphs

`pages upsertReportPage` at `/market`, title "Market today", layout
`dashboard`, private:

- `bar-chart` over `trending_tokens`, transform
  `{ type: "groupBy", field: "symbol", metric: { field: "change24h", op: "avg" } }`,
  `config: { xField: "_group", yField: "_value" }`, titled "24 hour change,
  trending coins".
- `bar-chart` over `trending_tokens`, transform
  `{ type: "groupBy", field: "symbol", metric: { field: "symbol", op: "count" }, sort: { field: "_value", direction: "desc" }, limit: 10 }`,
  `config: { xField: "_group", yField: "_value" }`, titled "Most often
  trending this week".
- `table` over `trades`, titled "Trades", columns symbol, side, entryPrice,
  exitPrice, resultUsd, status.

The report widgets group by day at the finest (`timeSeries` granularity is
`day`, `week` or `month`), so intraday graphs live on the dashboard's
sparklines, not on this page.

## Flows

**Trending tokens**, every 30 minutes (`*/30 * * * *`). Pass
`{ dashboardId, watchingKey }` in `scriptInput`, where `watchingKey` is the
Watching column's key from step a, plus `coingeckoKey` if they gave one. The
script:

1. Fetches `https://api.coingecko.com/api/v3/search/trending` with `fetch()`
   (header `x-cg-demo-api-key` only when a key was given). Each `coins[].item`
   has `symbol`, `name`, `score` (its place in the trending list, counting
   from 0) and a `data` object with `price` (a number),
   `price_change_percentage_24h.usd` (a number) and `market_cap` (a
   formatted string like `"$892,112,076,135"`, not a number). Store
   `rank = item.score + 1`, so 1 is the top; `market_cap_rank` is the coin's
   rank by market cap, not its trending place. Read every field defensively:
   these are third party shapes. Store a number field only when the value
   really is a finite number, and leave it out otherwise, because
   `insertRecords` rejects a row whose number field holds a string.
2. Fetches new launches from pump.fun. **pump.fun has no documented public
   API.** Its website calls an unofficial frontend API (hosts like
   `frontend-api-v3.pump.fun`). Before you deploy, test a candidate URL with
   `curl` and read the shape. If nothing answers, leave pump.fun out, keep the
   `pumpfun-new` widget with one row "Not connected", and list it as missing.
   Wrap this fetch in its own try and catch, so a pump.fun failure never stops
   the CoinGecko part.
3. Reads the previous top three **before** inserting anything:
   `mirra.data.queryRecords` on `trending_tokens` with
   `filter: { rank: { $lte: 3 } }`, `sort: { fetchedAt: -1 }` (newest first)
   and `limit: 3`. Those are the last run's places 1 to 3. No rows means this
   is the first run: it is the baseline, and step 6 proposes nothing.
4. Writes the CoinGecko rows with one `mirra.data.insertRecords` call into
   `trending_tokens`, and the pump.fun rows, if any, with a second call into
   `pumpfun_tokens`.
5. Repaints `coingecko-trending`, `pumpfun-new`, `top-mover` and every
   `watch-<symbol>` sparkline with `mirra.dashboards.updateWidgetData`. For a
   sparkline, read that symbol's rows (`filter: { symbol }`,
   `sort: { fetchedAt: -1 }`, `limit: 48`), reverse them so the oldest comes
   first, and paint their `priceUsd`. A watched token with no rows yet keeps
   its empty state.
6. Unless step 3 found no rows, when a coin has `rank` 1 to 3 now and was not
   in the previous top three, calls `mirra.items.proposeItem` once, with
   `boardStatus: watchingKey`, titled "Look at <name>, new in the top three".
   At most one proposal per run.
7. If the human said yes to question 4, also sends
   `mirra.feedItems.createFeedItem` with `category: "update"` and the
   `dashboardId`, for that same new coin only.

On a test run (`dryRun: true` in its input) it still fetches, inserts and
repaints, but makes no proposal and sends no feed item; it logs what it would
have sent.

Return `{ success: false, noOp: true, reason }` when the feeds answered but
nothing changed, so a quiet hour is not counted as a failure.

Keep the collections small: once a day, the same flow (or a second one at
`0 4 * * *`) can `mirra.data.deleteWhere` rows older than 7 days from
`trending_tokens` and `pumpfun_tokens`.

## Optional: watchlist prices with the crypto features

`crypto getPrice` (`tokenAddress`, optional `chainName`) and
`crypto monitorPrice` (an alert above or below a price that runs a script) give
exact prices for the desk's own token addresses. They belong to the server's
crypto features, which are on for the hosted service and off on a self-hosted
server unless its operator sets `CRYPTO_ENABLED`. Call `getPrice` once first;
if it errors with an unknown operation, skip this part and fill the watchlist
from `trending_tokens` instead. Never call `crypto sendToken`: setup moves no
money.

## Tools to connect

- **CoinGecko**: works without a key at a low rate. A free demo key raises the
  limit.
- **pump.fun**: no key and no official API; see the flow.
- **Telegram** (optional): many desks follow calls in Telegram groups; connect
  it in the app if they want a flow on those messages later.
- **X** (optional): `twitter advancedSearch` can read what people say about a
  symbol. Setup does not build this; mention it as a next step.

## Missing list to expect

- Their own trades, entry and exit rules: only they have them.
- Token addresses for the watchlist.
- pump.fun, if the unofficial endpoint did not answer.
- A CoinGecko key, if they want faster updates.
