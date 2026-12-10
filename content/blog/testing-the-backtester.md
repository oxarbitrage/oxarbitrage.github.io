+++
title = "Testing the Backtester"
date = 2026-12-09
template = "page.html"
description = "I checked hftbacktest, a popular open-source tool for testing trading bots, against 13 days of real Bitstamp order books. It showed the wrong best price 4 % of the time."
+++

Before you risk money on a trading bot, you test it on the past. A **backtester** replays recorded market data and pretends your bot was there: which orders it would have placed, which would have filled, what it would have made.

So the backtester had better see the same market that really happened.

[hftbacktest](https://github.com/nkaz001/hftbacktest) is the best-known free backtester for fast trading and market making, with over 5,000 stars on GitHub. I had just built my own simulator, [mm-latency-lab](https://github.com/oxarbitrage/mm-latency-lab), on 13 days of Bitstamp order books that I recorded in November 2026. Before trusting either tool, I fed both the same data and compared them. The short answers:

- **hftbacktest showed the wrong best price 4.2 % of the time.**
- **A fix already existed**, in a pull request nobody had merged. So did fixes for several accounting bugs that I found while testing.
- I put them together, with tests, in [a fork](https://github.com/oxarbitrage/hftbacktest).

* * *

## A market that isn't there

The **order book** is the list of everyone's waiting orders: buyers on one side, sellers on the other. The **best price** is the highest buyer and the lowest seller. Almost everything a market-making bot does starts from those two numbers.

I compared them at every one of about 87 million events, whenever my book was in a normal state:

| | hftbacktest 2.4.4 | with the fix |
|---|---:|---:|
| Time with a wrong best price | 4.2 ± 0.4 % (2.5 to 6.5 % by day) | 0 |
| Events with a wrong best price | 2.6 million | 0 |
| Separate episodes | 170,721 | 0 |

A typical episode lasted 65 ms, and the longest 45 seconds.

The cause was already reported as [issue #345](https://github.com/nkaz001/hftbacktest/issues/345), by someone using CME futures data, so it isn't specific to Bitstamp. Sometimes an order arrives at a price that crosses the book: a buy above the lowest seller, for example. It's gone a moment later, but hftbacktest had hidden the other side to make room for it and didn't bring it back. Until those prices changed again, the bot saw a market with sellers missing.

The fix is [pull request #348](https://github.com/nkaz001/hftbacktest/pull/348), by rxj0102. I decided before running anything that a difference would count as this bug only if #348 removed it. It removes all of them.

* * *

## Does it change the results?

Yes, and in the flattering direction. I ran a simple bot that always matches the best price (10 ms delay, 0.01 BTC per order, no fees) through both versions. With the fix it gets 3.2 ± 0.4 % more trades (13 of 13 days) and makes €32 ± 6 less per day (12 of 13 days).

So the bug made the bot look better than it was. That's the dangerous kind: nobody goes looking for a bug that makes their strategy look good.

* * *

## Counting the trades

A backtester also has to keep the books: after every trade, how much do you hold and what did you pay? I wrote 17 small cases where the answer is known, such as "an order for 2 fills in two pieces, so you hold 2". hftbacktest got all 17 wrong. Some examples:

- **Partial fills were lost.** An order filled in two pieces counted only the last piece ([issue #316](https://github.com/nkaz001/hftbacktest/issues/316)).
- **A cancel or a change after a fill counted the fill twice.**
- **A changed order traded its old size.**
- **An order that swept several prices counted only the last price.**

I also ran random streams of orders through all three of hftbacktest's order books and compared them with a plain reference book. Upstream failed 7 of these 9 tests.

Bitstamp sends market orders in a special way: as an order at a price of 999,999,999 (to buy) or 0 (to sell) that's gone immediately. On hftbacktest, the first one makes it scan the book one price step at a time, practically forever. The second deletes every buyer.

* * *

## Most of the fixes were already written

hftbacktest's maintainer hasn't merged anything since December 2025, and 19 pull requests are waiting. Most of the fixes I needed were among them, by rxj0102 (#348, #349), Vedant Jawandhia (#323) and rux-eth (#331). Two more had been worked out in review comments on #323 by Altairpaca and CthulhuMythos, but never made it into a pull request. What I did:

- tested all of them against the real data and the known cases;
- applied the reviewers' fixes, and added one I didn't find anywhere: a changed order traded its old size;
- wrote the tests. Each fix I committed has a test that fails without it.

[The fork](https://github.com/oxarbitrage/hftbacktest) keeps everyone's commits under their own names. It's a fork with fixes, not a replacement: there are no releases, and no promise of updates. Upstream remains the project.

* * *

## Not a bug, but worth knowing

hftbacktest fills a waiting order whenever the other side's price reaches it, even if no trade happens. That rule is documented. On this data, it filled fixed orders about 6 times as often as my simulator (5.7× counting all fills, 6.2× averaging the 13 days), which waits for real trades to work through the queue. About 80 % of hftbacktest's fills came with no trade behind them.

Neither rule is the truth; the truth needs real fills from your own account. But if a backtest says a strategy gets lots of fills, it's worth knowing which rule produced them.

*Update, 10 December:* the extra fills also look better than real ones. A minute after the fill, the fills both simulators agree on had lost about 2.1 basis points (0.021 %), the extra ones only 0.6, so a backtest with the touch rule overstates fill quality too. The fork now has an [example](https://github.com/oxarbitrage/hftbacktest/blob/main/hftbacktest/examples/fill_quality.rs) that measures this on your own data.

* * *

## What this doesn't show

- **Other markets.** This is one market (BTC/EUR), one exchange and 13 days.
- **That my book is right.** The comparison uses my simulator as the reference. Where they disagreed, I only blamed hftbacktest when its own pull request removed the difference.
- **The Python side.** The fixes are in the Rust core. I didn't test a Python build of the fork.
- **Real profits.** The bot is a test probe, not a strategy. It loses money in both versions.

* * *

## Try it

```sh
git clone https://github.com/oxarbitrage/hftbacktest && cd hftbacktest
cargo test -p hftbacktest --lib --tests
```

That runs the original tests and mine; they all pass. The [README](https://github.com/oxarbitrage/hftbacktest/tree/fork-2026.12) lists every fix, who wrote it, and what's still missing. To see upstream fail the same tests, use the `upstream-with-tests` branch, which is upstream unchanged plus only my tests:

```sh
git checkout upstream-with-tests
cargo test -p hftbacktest --no-fail-fast --lib --tests -- --skip market_buy_sentinel
```

Upstream's own 22 tests pass there, and 27 of mine fail. The skipped one never finishes on upstream.

*Source: my own recordings of Bitstamp's public market data. Bitstamp has no part in this post and doesn't endorse it.*
