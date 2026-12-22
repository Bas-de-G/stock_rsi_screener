# Working on this repo

Notes for anyone — human or coding agent — making changes here. Codex reads this
file by convention; `CLAUDE.md` points at it so both agents follow the same
rules.

## What this is

A screener that watches ~400 tickers for a double-crossing pattern in both
directions: **buy** on two upward crosses of RSI 30, **sell** on two downward
crosses of 70. Screened on four horizons (1h / 4h / 1d / 1w), each with its own
cross window, valuation margin and suggested leverage, and grouped into six
market filters (sp500 / nasdaq / europe / asia / penny / crypto) a ticker can
belong to more than one of.

A pattern only counts as a *live* signal while its **second** cross sits inside
the horizon's lookback from now and RSI is still on the signalling side. Age is
measured from the completing cross, not the first one: the pattern doesn't
exist until it completes, and measuring from the start charged a pattern's own
span against its freshness. Morningstar
fair value then grades it — required for the rocket — and earnings growth acts
as a veto on top (the value-trap case: cheap, but earnings shrinking).

The RSI half, and earnings growth alongside it, run themselves on GitHub
Actions — both come from TradingView's free scanner endpoint, no login needed.
The valuation half runs from a laptop, on purpose — see "Credentials" below.

## Layout

| Module | Owns |
|---|---|
| `screener/config.py` | `config.yaml` loading and validation |
| `screener/tradingview.py` | live RSI (TradingView) + historical closes (Yahoo) |
| `screener/rsi.py` | Wilder RSI, used for backfill only |
| `screener/signals.py` | pattern detection and the valuation gate |
| `screener/storage.py` | SQLite: `rsi_history` (+ earnings growth), `valuations`, `signals` |
| `screener/fairvalues.py` | the committed `fair_values.yaml` |
| `screener/morningstar.py` | logged-in scraping of price + fair value |
| `screener/dashboard.py` | the self-contained HTML page |
| `screener/earnings.py` | the event-risk window around a results release |
| `screener/journal.py` | the append-only `recommendations.csv` |
| `screener/coingecko.py` | the crypto universe: ranking, and what to exclude |
| `screener/drawdown.py` | the crypto gate: distance below the all-time and 6-month highs |
| `screener/outcomes.py` | forward returns, and the random-entry baseline |
| `screener/strategies.py` | take-profit / stop-loss exit rules, walked bar by bar |
| `screener/ruleone.py` | Phil Town's Rule #1 sticker price, MOS and score |
| `screener/scoring.py` | the weighted 1–10 conviction score (shadow mode) |
| `screener/historical.py` | the `history.html` Historical Dashboard |
| `screener/universe.py` | choosing which companies belong on the watchlist |
| `screener/notify.py` | the phone (ntfy), webhook and GitHub-issue transports |
| `screener/notified.py` | the committed `notifications.json` — what's already been announced |
| `screener/cli.py` | commands, and the glue between all of the above |

## Rules that aren't obvious from the code

**Everything is scoped by horizon.** `rsi_history` and `signals` are both keyed
`(symbol, horizon, …)`, and `rsi_series`/`all_signals`/`signal_exists` all take
a horizon. Forgetting one silently mixes hourly and weekly bars into a single
series. `config.Horizon` carries the three things that scale with holding
period — `window_days`, `margin`, `leverage` — so nothing should hardcode them.

**Intraday bars are keyed by timestamp, daily/weekly by date.** A 1h bar's
label is `2026-08-04T18:49`; a daily one is `2026-08-04`. Both sort correctly
as strings, which is what `rsi_series`'s ORDER BY relies on. Crucially,
`date.fromisoformat` *rejects* the intraday form on every supported Python —
use `signals._moment`, which parses both. That bug made every intraday pattern
raise, so no intraday signal was ever recorded.

**`backfill` never skips an intraday horizon.** The skip-if-seeded rule applies
only to daily and weekly bars. An hourly history collected an hour ago is
already missing bars, so 1h/4h always refetch; the upsert dedupes.

**`fair_values.yaml` is the source of truth for fair values. SQLite is derived.**
Never write a fair value straight to the database. The `.db` is gitignored
locally, rebuilt from scratch by CI, and binary — a value written only there is
invisible in review and lost on the next rebuild. Write to the YAML via
`fairvalues.save_fair_value`, then call `cli.sync_fair_values` to fold it in.
`sync_fair_values` treats the file as authoritative: an entry removed from it is
cleared from the database on the next run.

**Never commit anything under `data/`.** It's gitignored. CI force-adds it, and
only on `main` (see the branch guard in `.github/workflows/daily.yml`). A human
committing it will collide with the bot.

**One unreadable ticker must never stop the run.** Every per-symbol
`MarketDataError` used to set `exit_code = 1`, and `run` is the second step in
`daily.yml` — so a single symbol TradingView stopped serving skipped evaluate,
prune, dashboard, the commit and the Pages deploy behind it. Nothing was
published at all while 470 tickers were being read perfectly. That happened
three times; the last, FER, cost three days.

`cli._report_unresolved` collects them instead and fails only when more than
`UNRESOLVED_TOLERANCE` (10%) of the watchlist is unreadable, which is what an
outage looks like from inside the loop — the genuinely global case never gets
there, because `fetch_live_batch` raising already returns 1. Keyed by symbol,
not by (symbol, horizon): four horizons would otherwise count one dead listing
as four failures and trip a 20-ticker tolerance on its own. Tolerated is not
silent — the block naming every symbol always prints, and under Actions a
`::warning::` annotation puts it on the run summary without reddening it.

**A vendor symbol going quiet is not a corporate action.** BME:FER began
returning `symbol_not_exists` while EURONEXT:FER quoted a sensible price, which
reads exactly like a completed relisting; it was repointed to Amsterdam on that
basis and the reasoning was written up in `config.yaml`. It was wrong. Madrid
came back four days later, and it is the *Amsterdam* line whose Yahoo history
stops on the day of the switch. Nothing available at the time distinguished an
outage from a move — the deciding evidence was which line kept printing, which
only existed days later. Confirm a venue change against a second source
(Yahoo's history for both lines is enough) before editing, and note that with
the tolerance above the question is no longer urgent.

**The watchlist only ever grows.** `screener universe` proposes additions and
nothing else. A ticker that has left an index, been renamed, or gone quiet
keeps its entry, its history and its card — dropping it would take its chart
and its recorded patterns with it, and those are the record the screener is
judged against. If a name really has to go, that is a hand edit with a reason.

**RSI is batched; Yahoo is not.** One TradingView scan covers every ticker on
every horizon in a single request, so the watchlist can grow almost freely on
that axis. `backfill` is one Yahoo request per ticker *per horizon* and cannot
be batched, which makes it the real cost of a bigger watchlist — hence
`--max-new` for first-time seeding and the ~daily refresh for intraday history
(`INTRADAY_REFRESH_AFTER`). Check what a change does to *that* count, not the
RSI one.

**Never report a hit rate without the baseline next to it.** Equities drift
upward, so any long strategy scores above half and returns positively over a
rising sample — including entries picked by a coin. `outcomes.baseline_outcomes`
is that coin, and the only number worth reading is the gap. A cohort table
without it will be believed, and it should not be.

**The drawn paths must be spread across the record, or the picture contradicts
the number beside it.** On a fast horizon dozens of patterns complete in a day,
so "the newest 24 that have matured" are all from the same few sessions —
`historical._drawable` once drew the 1h strong-buy panel from **three days** out
of a two-year pool. That is one market moment sampled 24 times, and if that week
was a bad entry nearly every line is red: the panel showed 8 green against 16
red under a headline hit rate of 62.5%, and the 1h buy panel 4 against 20 under
56.4%. A reader trusting their eyes over the number was being misled by the
chart and was right to distrust it. `_spread` samples evenly over the
date-ordered pool; `_named` spreads again over the drawn set, because taking the
first twelve of twenty-four date-ordered lines re-clusters exactly the ones
anybody reads. Expect the drawn hit rate to sit within ~10pt of the cohort's —
that is sampling noise at n=24, and a gap much larger than that is this bug
coming back.

**The y-axis is trimmed to the paths, never to the extremes.** Fitting it to
min and max hands the whole vertical scale to one runaway: a path reaching 628
on the hourly strong-sell panel squeezed the mean, the baseline and 23 other
paths into the bottom fifth of the frame. `_bounds` fits at least `_AXIS_FIT`
(90%) of *paths* and lets the rest clip — measured per path, not over the
pooled points, because a path is 61 points and one runaway is ~5% of the values
on a 24-path panel, comfortably inside a 2% tail. One path, one vote. The 100
line, the cohort mean and the baseline are always inside the frame whatever the
trimming says, the traces sit in a `clipPath` (SVG does not crop to the
viewBox, so an unclipped outlier draws over the panel below), and the caption
says how many were cut off — a line stopping at the top edge otherwise reads as
a line that ended.

**A forward return is only measurable where the daily history reaches back to
the signal.** Each horizon is backfilled to its own depth — five years of weekly
bars against two of daily ones — so a 2023 weekly pattern sits years before the
first daily bar, and "the next twenty bars" silently becomes twenty bars from
two years later. That one bug reported the 20-day buy cohort as +11.4% when it
is +1.6%. `forward_outcomes` refuses to measure an uncovered signal; if you
change how history is fetched, check that guard still holds.

**A London page can quote the price in pence and the fair value in pounds.**
Not a hypothetical: Babcock's page prints `GBX1,002.82` in the header and the
entire Price vs Fair Value card in pounds — `Fair Value £10.85`, `1-Star Price
£12.37`. Every candidate is a hundredth of the price, all are correctly
rejected as implausible, and the scrape records nothing while reporting that
the page loaded. Rolls-Royce and Rentokil quote the same card in pence and
scrape fine, so it varies by page, not by exchange — Babcock carries a
*quantitative* rating rather than analyst coverage, which is the visible
difference.

`_fair_value_from_text` retries the plausibility test against the candidate
x100, and only for a ticker whose own `currency` is GBX. Two things about that
are load-bearing. It reuses the one band rather than adding a second threshold,
so a value implausible in pounds *and* in pence is still refused — this widens
what can be read, never what is believed. And the ticker's currency is what
authorises it, not the arithmetic: without that marker, x100 is
indistinguishable from a parse error two orders of magnitude out, which is
exactly the UNH `$16`-against-`$409` case the guard exists for.

**A crypto ticker has no fundamentals, and nothing may invent them.** Crypto
entries carry no `morningstar:` field, so `Ticker.valued` is False and there is
no fair value to grade against. What grades them instead is
`screener/drawdown.py`: how far below their own highs they trade, on **two**
clocks, both of which must pass.

One clock would not do, and this is the part to keep. A single "how far below
its all-time high" test is another way of saying the price has fallen, which is
what the RSI signal already said — it would confirm nearly everything it saw
while looking like an independent second opinion. Two clocks disagree often
enough to be informative: Zcash sits 74% below its record and 4% off its
6-month high, Uniswap 87% below its record and *at* its 6-month high, Bitcoin
Cash 94% and 49%. Requiring both admitted 5 of 18 assets on the daily chart
against 16 for the all-time leg alone.

The all-time leg is a global floor because it is a fact about the *asset*; the
recent leg uses `horizon.margin` because it is a fact about the *trade*, the
same 10%-to-50% scale the equity gate uses. `Row._grade` is the single place
that picks which gate applies, so `is_strong` cannot tell the two apart — and
`journal.recommendation_from` must read that same grade, or a published crypto
strong buy is recorded as a plain signal and the record disagrees with the page.

It is not a valuation and the card says so. Whether it predicts anything is
open; every crypto row is journalled with its two drawdowns in `extra`,
passing *and* failing, so the Historical Dashboard can settle it.

The same rule killed the conviction score for these tickers. The first version
scored Bitcoin **6/10 on 24% coverage**, and every point came from "Earnings
timing: no release near" — an asset credited for staying clear of results it
can never have. `_conviction` now returns None when a row is unvalued, and the
card drops the Rule #1 and EPS-growth placeholders too: "no data *yet*"
promises something that will never arrive. If you add a factor, ask whether an
asset with no filings can score on it.

**An alert rule gated on "strong" alerts never on crypto, not merely less.**
`_notify_new_strong_buys` required `is_strong`, which requires a valuation, so
adding crypto to `notify.push_markets` on its own would have changed nothing —
the strong gate blocks it upstream and the phone stays silent while the config
reads as correct. Unvalued tickers are announced on the fired pattern instead,
under the ledger kind `pattern` rather than `strong` so the two never dedupe
against each other and the 12-hour cooldown is counted per kind. The push says
`PATTERN 📈`, never `STRONG BUY 🚀`: a notification is read in three seconds and
acted on without opening anything, so it is the one place the distinction the
dashboard makes carefully must not be blurred.

**Exclude crypto by CoinGecko id, never by ticker symbol.** Symbols are not
unique. A token called "Mezo Wrapped BTC" carries the symbol `BTC`, so
filtering the wrapped-tokens category by symbol removed *real Bitcoin* — rank 1
— and left a crypto watchlist that read perfectly sensibly without it. Ids
(`bitcoin` vs `mezo-wrapped-btc`) cannot collide. Yahoo symbols have the same
trap in reverse: `{SYMBOL}-USD` is right for most and wrong for Uniswap
(`UNI7083-USD`) and Sui (`SUI20947-USD`), where the bare form returns a
malformed chart rather than an error.

**A strategy is an exit rule times a selection, and the walk belongs to the
exit rule alone.** `strategies.exits` (when to get out) and
`strategies.selections` (which signals, which charts) cross into the
leaderboard, so seven and six make forty-two from thirteen lines of config.
Walking a price path is the expensive part and depends only on the exit rule,
so each rule is walked once and the selections filter the same trades
afterwards -- which also guarantees two strategies sharing an exit rule are
looking at literally the same trades rather than two similar sets.

**Every leaderboard row needs a baseline for its own holding period.** Not one
baseline for the page: this sample covers a period equities spent mostly
rising, so a 60-day hold posts a good number for reasons that have nothing to
do with the screener, and comparing it against a 20-day random entry would
flatter it twice. With the baselines in place, only 12 of the 42 strategies
beat a coin held the same length of time -- and several rows that look clearly
profitable are below it. Without them the page would have read as forty-two
winners.

**A take-profit/stop-loss strategy must walk the path, never the extremes.**
`outcomes` stores `max_gain` and `max_drawdown`, so a +5/−5 rule looks like a
query: won if it ever reached +5%, lost if it ever reached −5%. Those columns do
not record *which came first*, and a volatile name routinely hits both — so that
query answers "did it ever touch +5%", a much easier question than the one
asked. Every rule would score better than it deserves, tight stops most of all.
`strategies.walk` iterates the bars in date order and exits at the first breach.
The `outcomes` extremes are for describing a window, never for resolving a rule.

**And exit at the close that breached, not at the barrier.** We hold daily
closes: a stop touched at 11am and recovered by the bell is invisible, and a gap
opens straight through the level. Recording −5.0% when the close was −6.3% would
flatter every rule at exactly the point the flattery matters most. The tighter
the barriers, the more of the real path falls between the closes we can see —
which is why `history.html` says so on the page rather than in a docstring.

**Rule #1 runs backwards, and must keep doing so.** Run forwards — pick a
growth rate, compute a sticker, compare — it marked 204 of 226 companies red,
which cannot rank the 204. `implied_growth` inverts it: what rate does today's
price already demand? That is scored against a *range* of what the company has
delivered (`growth_rate` for the pessimistic case, `base_growth` for the
central one), and the gap is continuous, so it ranks. If you change the
scoring, check the distribution across all ten buckets on live data — a band
that is 90% one colour is the bug this replaced.

**Rule #1 is dominated by one assumption, so never print it as a price.**
`sticker ~= EPS x (1+g)^10 x PE / 8`, and g at 10% versus 15% moves it about
2.4x. `ruleone` returns a band and a 1-10 score for that reason, and the card
prints the growth rate beside them — a sticker price without the guess behind it
cannot be argued with. Three of Phil's inputs are unavailable from a free feed
(equity growth rate, historical average P/E, normalised EPS) and each has a
stated substitute in the module docstring; if you change one, change the
docstring and the test that pins the live case which forced it.

**The `signals` table is a live view, not a ledger.** `cli._rescore_signals`
rewrites every pattern's `price`, `fair_value` and `valuation_pass` whenever a
fair value is recorded, right back through the history. That is correct for the
dashboard — an old pattern should show today's verdict — and fatal for
measurement, because a March signal then carries August's valuation and any hit
rate computed from it is reading the future. Anything asking "was this a good
call?" must read `recommendations.csv`, which is written once and never
touched again.

**Notification state must never live in `data/screener.db`.** The database is
only committed by the last run of the day (the deferral guard in `daily.yml` —
it's a 50 MB binary that deltas badly in git), so every intraday run reads back
the copy from last night's close. Anything that has to be remembered *between*
runs on the same day belongs in `notifications.json` at the repo root, which is
committed on every run. This started as a table in the database and had to be
moved: the same strong buy was emailed four or five times in an afternoon. See
`screener/notified.py`.

**Adding a column to `recommendations.csv` needs the header widened, not just
the dataclass.** Rows are appended one at a time (so a crash mid-run loses
nothing), which means a `DictWriter` built from today's `COLUMNS` will happily
write 37 values under a header listing 23 — and every column from there on is
misaligned. This already happened: the Rule #1 columns went in without it, and
54 of 488 rows sat on disk 33 wide under a 23-wide header, so every Rule #1
value in the journal was unreadable by any CSV reader. Nothing warned, because
a ragged CSV is valid text. `Journal._widen` now rewrites the file under the
current header on open and recovers the values positionally — which works only
because every column ever added went in *before* `schema` and `extra`. Keep
those two last.

**Deep value 💎 is a strong buy with a wider margin, and nothing more.** The
test is `is_strong` re-run at `deep_value.margin_for(horizon)`, which is
`max(horizon.margin, deep_value.margin)` — so it can never be looser than the
strong buy it extends, and the three entry bars (every buy ⊃ strong ⊃ deep)
nest. The margin is measured the way every horizon margin already is,
`price × (1 + margin) < fair_value`: 0.50 means fair value 50% *above* the price,
not "price at half of fair value" (that would be 1.00). The two readings were
measured before choosing and differ tenfold on the daily chart — 69 historical
strong buys against 5 — so if you change the number, check which one you mean.

Consequences worth knowing:

- **On 1w deep value equals strong buy.** The weekly margin is already 0.50.
- **Crypto can never be deep value.** The tier is defined by a fair value and
  an unvalued ticker has none; `_deep_dates` returns empty for it.
- **It is the only thing that rings the phone** under `notify.push_tier: deep`.
  Strong buys still open the GitHub issue and hit the webhook, and the ledger
  still records them — only the phone is quieter. Crypto stops ringing under
  `deep`, because it cannot qualify; `push_tier: strong` restores the old
  behaviour exactly.
- **Its own ledger kind, `deep`.** A strong buy that later becomes deep value
  (a fair value re-scraped higher) is announced again as deep. That escalation
  is news, and under `deep` it is the only version of the news that rings.
- **Its own journal verdict.** `verdict_for` records `deep`, because the record
  must say what the page said. `deep` ⊂ `strong`, so anything counting strong
  buys in `recommendations.csv` wants `verdict in ("strong", "deep")`.
- **Its historical leaderboard rows are the most hindsight-prone on the page.**
  Membership is judged against today's fair value, and analysts tend to raise a
  fair value after a rally — so the entries that went on to win look the most
  discounted in hindsight. When the tier shipped, `Hold 60d · 4h+1d · Deep value
  only` ranked first of 49 at +15.6% over 280 trades while plain strong buys on
  the same charts were negative on every exit rule. That gap is the kind of
  result to distrust until `recommendations.csv` confirms it.

**The phone filter is not the dedupe.** `notify.push_horizons` gates the ntfy
push only; the webhook and the GitHub issue still carry every timeframe, and a
held signal is still written to `notifications.json`. The ledger tracks the
announcement, not the transport — recording only what was pushed would
re-announce an hourly signal on every run for as long as it stayed fresh.

**The conviction score decides nothing (`scoring.SHADOW`).** `is_strong` still
picks the rocket and rings the phone. The composite is computed, shown and
journalled with the weights that produced it, so it can be measured against the
existing rule before replacing it. Don't wire it into a verdict until the
journal says it beats what's there.

**`rsi_history` only ever grew, and the prune rule that held it back stopped
working silently.** Bars are upserted and never removed. `screener prune` (in
`daily.yml`, unconditional) used to drop intraday bars older than *both* the
chart window and the symbol's first daily bar — and that second test quietly
became a no-op once daily and intraday history were seeded from the same date
(2024-08-23 live). Nothing matched, two years of hourly bars piled up, and the
file hit **103 MB — past GitHub's hard 100 MB limit**, not the 50 MB warning.
The push was rejected at the pre-receive hook, which failed the commit step and
skipped the Pages deploy behind it, so every dispatched run published nothing.

The rule is now: **drop an intraday bar older than the window unless a recorded
pattern completed on it.** That signal bar is the one thing outside the chart
window still reading intraday history — `cmd_evaluate` and
`historical.collect_panels` both look up `signal.up2_date` to price a pattern at
the moment it fired, and losing it doesn't shorten a chart, it drops the signal
out of every historical cohort. 12,096 such bars against 589,604 intraday rows,
so protecting them costs 2%.

Two things that bite:

- **Prune to `chart_days + 1`, never `chart_days`.** `dashboard._visible_crosses`
  detects over `window + 1` bars because a cross compares a bar with its
  predecessor; pruning to exactly the window throws that lead-in away and
  undercounts a cross on the left edge.
- **Daily and weekly bars are never pruned.** `trajectory` and
  `forward_outcomes` walk the *daily* series from a signal forward, so it has to
  reach back to the oldest signal on the page — currently 2024-08.

Verified the way the original was: replayed against a copy of the live database,
490,950 bars removed, **all five pages byte-identical**, all 35,890 outcomes and
93,964 strategy trades unchanged after re-running `evaluate`, 103.1 MB → 53.9 MB.

`daily.yml` also now skips the snapshot (with a `::warning::`) rather than
letting an oversized file fail the job — the database is regenerable and the
published page is not, so it must never be the thing that stops publishing.
With intraday bounded, daily bars are the growth driver: ~180k rows a year,
roughly 27 MB, which reached 91.5 MB on
2026-12-21, well ahead of the 2028 this note once predicted.

**The committed database leaves out everything `evaluate` recomputes.** Two
changes took it from 91.5 MB to 33.4 MB, growing ~0.08 MB a day rather than
~0.35:

- **The five big tables are `WITHOUT ROWID`.** An ordinary table with a text
  primary key stores the key twice, and here the key is most of the row.
  `Store._drop_rowids` rebuilds an older file once, on first open. These tables
  therefore have **no `rowid` column** — address rows by their key.
- **`screener slim` empties `outcomes` and `strategy_trades`** in CI, after the
  pages are built and before the commit. So a freshly pulled database has *no*
  measurements, by design: `dashboard` runs `evaluate` itself when it finds one,
  and `backtest` asks you to. Don't put anything in those two tables that can't
  be recomputed from prices on file.

Starting from empty also means they hold only what the current config produces.
`evaluate` only upserts, so rows for retired exit rules and removed tickers used
to linger, and the leaderboard went on counting INDV after it was delisted and
dropped. Replayed on the live database: every price, signal and valuation row
unchanged, the four live pages byte-identical, and only INDV's 16 trades gone
from the history page.

**Running the screener locally modifies a tracked file, which blocks `git
pull`.** `data/screener.db` (and the CSVs) are force-added by CI, so they stay
tracked even though `.gitignore` covers them. Any local `backfill`/`run`/
`dashboard` invocation dirties that file; the next plain `pull` refuses rather
than overwrite it. Fix: discard it, don't merge it — it's fully regenerable —
`git checkout -- data/screener.db data/latest.csv data/signals.csv && git pull`.

**The signal predicates are deliberately separate** (`screener/signals.py`):

- `valuation_passes(price, fair_value, config)` → `(known, confirms)`. `known` is
  False when there's nothing to compare; `confirms` answers "does the valuation
  agree?" — not "is this a signal?"
- `earnings_growth_passes(growth)` → the same `(known, confirms)` shape, for YoY
  EPS growth. `confirms` is any positive number — no threshold to tune.
- `signal_fires(confirms, config)` → whether it counts as a buy signal at all.
  With `fire_without_valuation: true` the RSI pattern stands alone. Deliberately
  takes only the valuation's `confirms` — earnings growth never gates firing,
  only grading, so a soft quarter can't silently suppress a signal.
- `is_strong(valuation, *vetoes)` → whether it earns the rocket. The factors
  are **not** peers: the valuation is required (unknown or disagreeing means
  never strong), and everything after it can only veto. That's what keeps
  earnings growth a filter on the thesis rather than a substitute for it.
- `signal_is_live(signal, series, config, threshold)` → whether a recorded
  pattern is still tradeable: both crosses inside the lookback measured back
  from the latest bar, and RSI still on the signalling side. Detection records
  everything; liveness decides what gets shown and scraped.

Collapsing these back into one function breaks the "fire on the pattern, grade
on independent factors" behaviour the dashboard is built around. Adding a third
grading factor later is just another `(known, confirms)` pair passed to
`is_strong` — the signature doesn't need to change.

**`signals` is a complete log; the dashboard shows only live ones.** Detection
records every pattern it ever finds, both directions, all horizons — that's
the historical record. `signals.signal_is_live` decides what's actionable now,
and `dashboard._collect` filters through it. Don't conflate the two: dropping
a pattern at detection time would lose history you can't recover.

**Buy and sell are mirrors, and the mirroring is not just the crosses.** The
valuation rule flips (`cli._gate_for`) — what argues for buying is price below
fair value, so what argues for selling is price above it. Earnings growth
flips too (`cli._growth_for`): growing earnings argue *against* a sell. Get
either wrong and the sell side silently grades backwards.

**Cross detection needs one bar of lead-in.** A cross compares a bar against
its predecessor, so slicing the visible window throws away the predecessor of
its first bar — a cross landing exactly on the left edge then goes uncounted.
`dashboard._visible_crosses` detects over `window + 1` bars and shifts the
indices back. Without it, cards showed "1 upward cross of 30" directly above a
completed up/down/up pattern, which by definition needs two. Any future code
that counts crosses over a slice has the same trap.

**The scraper never trusts the page's own price.** `_price_from_text` takes
the first currency-prefixed figure on the page, which is regularly the wrong
one — on AMD it read 1.62 for a ~$200 stock, and on a sparse layout it returns
the fair value itself. The screener already holds an authoritative close from
TradingView in the listing's own currency, and `sync_fair_values` uses *that*
for the gate regardless, so `_extract` takes a `reference_price` that
overrides whatever the page said. The same reference disambiguates the fair
value: a candidate more than 10x off the real price is a parse error, not a
valuation — that's what fixed UNH reading $16 against a $409 price.

**`scrape` skips fair values checked within 40 days** (`--force` overrides,
`--max-age` retunes). Kept in `_drop_recently_checked`, deliberately separate
from `_resolve_scrape_targets`, so "you named a symbol that doesn't exist"
stays distinguishable from "that one is still fresh" — the first is a non-zero
exit, the second is the feature working.

**`watchlist` output is private, and the code enforces it.** Fred's ranked
CSV gets fair values written to a copy beside it, never to `fair_values.yaml`
-- the agreement is that those values are not published, and this repo is
public. `watchlist.assert_private` refuses any output path inside the repo
that git does not ignore (`private/` is ignored for this). Tickers the
screener already values are filled from the YAML and never revisited by
`watchlist`: `scrape` keeps them fresh, and Fred's page budget goes to the
ones nobody has read yet.

**A scrape result can be incomplete without raising.** `_scrape_on_page`
returns a `ScrapeResult` with `price=None` or `fair_value=None` when the page
loads fine, isn't a bot challenge and isn't signed out, but extraction still
finds nothing. Callers must check `result.complete` — `cmd_scrape` and
`cmd_run` both do. Trusting a half-filled result writes an ungradeable fair
value with no price beside it and then divides by None, and `TypeError` is not
a `MorningstarError`, so nothing catches it.

**The dashboard's market filter is pure CSS, and must stay that way.** Hidden
radio inputs sit before `.sheet`, and
`#mk-x:checked ~ .sheet .book-stocks .card:not(.in-x)` hides the rest. That
keeps the page working from `file://` and with JS off. The timeframe selector
can't work the same way — each horizon has different data — so it's links
between four separately-built pages. Adding a market means adding it to
`config.MARKETS` and `MARKET_LABELS`; the CSS rules generate from there.

**Stocks and crypto are two books, not two markets, and crypto is not a chip.**
The page splits on `row.valued` into `.book-stocks` and `.book-crypto`,
switched by a second radio group (`name="asset"`) on the same pure-CSS
mechanism. Crypto used to be the sixth market chip, which is what made the two
halves interleave: "All" put Bitcoin next to Unilever under one set of counts,
and a single `Strong 🚀 3` spanned two groups that earn the rocket by completely
unrelated rules — an analyst's fair value on one side, a two-clock drawdown on
the other. Each book now carries its own rule paragraph, tile strip and lead.

Three things about that are load-bearing:

- **Split on `valued`, not on the `crypto` tag.** `Row._grade`, `_conviction`
  and the card's own branches all key on `valued`, so using it here means the
  section a card is filed under cannot disagree with the rule it is graded by.
- **The market hide rules are scoped to `.book-stocks`.** Unscoped,
  `.card:not(.in-europe)` hides every crypto card too — and the chip that did
  it sits in the other section, out of sight, so Crypto just looks broken.
- **Crypto is still a market everywhere else.** `MARKETS`, `Ticker.markets` and
  `notify.push_markets` are unchanged; only the dashboard chips dropped it.
  `config.active_markets` no longer drives those chips — the dashboard derives
  them from the rows it is actually rendering, so a chip exists if and only if
  a visible card carries it.

The crypto book's lead (`_deepest_dip`) ranks by distance below the *six-month*
high, not the all-time one. The all-time leg barely moves week to week — an
asset 74% below its record is still 74% below it a fortnight later — so ranking
on it would print the same order every day. Like the deal of the day it is the
pick of what *fired*, not a second list of the rockets, so it is not gated on
the drawdown passing; the line underneath says whether the pick clears.

**Currency is not always dollars, and identifiers differ per venue.** Every
non-US listing needs its own `tradingview` / `yahoo` / `morningstar` /
`currency` fields, because all four differ:

- Amsterdam: `EURONEXT:ASML` / `ASML.AS` / `xams/asml` / EUR. TradingView uses
  one `EURONEXT:` prefix for the whole exchange group — `AMS:` and `XAMS:`
  both 404.
- London: `LSE:RR.` (trailing dot) / `RR.L` / `xlon/rr.` / **GBX**.

Rolls-Royce is the dangerous one: quoted in pence, not pounds.
`morningstar.check_units` rejects a price/fair-value pair more than 10× apart,
which is what catches a pence-vs-pounds mix-up before it reaches the gate.
Euro-quoted names don't trip it — EUR and USD are the same order of magnitude.

When adding a ticker, verify it against **both** TradingView and Yahoo before
committing, and check the two prices agree — that's what proves you've got the
same listing rather than a same-named symbol on another venue. The Morningstar
slug can't be verified from a script (their CDN returns HTTP 202 with an empty
body for valid *and* bogus URLs alike), so follow the MIC-code convention and
accept that a wrong slug means a dead dashboard button, nothing worse.

**Both grading factors are scored from *current* data, never from the signal
date.** `sync_fair_values` uses the latest close and today's fair value;
`sync_earnings_growth` is its counterpart and must be called alongside it.
Earnings growth used to be read from the bar at the pattern's own second
cross — which is almost always backfilled and carries no figure — so the
factor came back unknown on every signal and silently graded nothing: 0 of 72
on the live database. Both are quarterly fundamentals describing the company
now, not properties of one historical bar.

**Earnings growth only exists on live-fetched rows.** `rsi_history.earnings_growth`
comes from TradingView's scanner alongside RSI (`tradingview.fetch_live_rsi`) —
backfill has no historical source for it, so a signal whose `up2_date` was
backfilled rather than observed live shows earnings growth as unknown forever,
the same way an unchecked fair value does. TTM is preferred; FY is the fallback
for a stock too newly listed to have a trailing year (SanDisk, post its 2025
spin-off, is the live example).

**`signals.csv` rewrites, it doesn't append.** It's force-committed to `main`
by CI, so a copy from before any given schema change is sitting in git history.
A blind append under a grown header would misalign columns on every row after
that point — `storage.append_signal_csv` reads the existing rows back and
rewrites the whole file under the current header instead. Keep that pattern if
`Signal` grows again.

**History depth is sized to what's displayed, not to what Yahoo offers.** Only
`chart_days` (90) bars are ever plotted, plus 15 to seed Wilder's RSI and one
lead-in bar. Each horizon's `yahoo_range` lands at ~2.5x that. Asking for
Yahoo's full 730-day intraday depth gave 5,000 hourly bars a ticker — a 54 MB
database to show 2.8 MB worth. That matters because the database is committed
to git: at hourly runs it was ~9 GB a year, and GitHub warns at 1 GB. For the
same reason only the last scheduled run of the day commits it; intermediate
runs publish a fresh dashboard without snapshotting, which loses nothing
because `backfill` rebuilds every horizon from Yahoo each run.

**Tests must never touch the repo's real `config.yaml` or `fair_values.yaml`.**
`load_config` falls back to repo-root defaults for any storage path a test
config omits, so a fixture missing `fair_values:` points at the live file — and
a test that writes one overwrites committed data. That happened. `conftest.py`
now has an autouse guard that restores the file and fails the test.

**`backfill` skips a ticker that already has a full chart's worth of history**
(`>= dashboard.chart_days` rows), unless `--force`. That's what makes it safe
for `daily.yml` to call unconditionally on every scheduled run instead of the
old one-time-only guard (`if [ ! -f data/screener.db ]`), which meant a ticker
added to `config.yaml` after the database already existed — SanDisk was the
case that surfaced this — would never get backfilled by CI and would trickle
in one live row a day. If you add a threshold check like this elsewhere,
remember the point is "has enough for the *dashboard*," not "has the bare
minimum for RSI to compute."

## Credentials

There is **no password setting anywhere in this tool** — not in `config.yaml`,
not in `.env`, not in the code. `screener login` opens a real browser so the
account holder types their own password into Morningstar, and only the resulting
session cookie is saved, to `auth/` (gitignored).

Don't add a scraping step to `.github/workflows/daily.yml`. This repo is public;
an Actions secret is readable by anyone who can push a workflow, session cookies
expire every few weeks, and a datacenter IP running headless Chromium against a
subscriber-only page is the textbook bot-block signature. The valuation half runs
locally on purpose.

## Running things

```bash
pip install -r requirements.txt
python -m pytest tests/ -q          # 313 tests, fully offline

python -m screener.cli backfill              # seeds all four horizons
python -m screener.cli run                   # the scheduled job (RSI only)
python -m screener.cli dashboard --open      # writes all four pages

# Any of them can be pinned to one timeframe:
python -m screener.cli run --horizon 1h
```

Fair values, which need `python -m playwright install chromium` and a one-off
`screener login`:

```bash
python -m screener.cli scrape             # only tickers with a live signal
python -m screener.cli scrape --dry-run   # see what it would visit
python -m screener.cli scrape --push      # commit + push the YAML when done
```

## Tests

Offline by design — no network, no browser, no credentials — so they can't go red
because TradingView had a blip or Morningstar changed its layout. Mock Playwright
rather than driving it. `.github/workflows/tests.yml` runs them on Python 3.10,
3.11 and 3.12; 3.10 is the floor.
