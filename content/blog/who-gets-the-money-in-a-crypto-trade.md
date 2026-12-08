+++
title = "Who Gets the Money in a Crypto Trade?"
date = 2026-12-08
template = "page.html"
description = "I split 287,000 real Bitstamp trades between makers, takers and the exchange, then raced simulated bots to see what speed is worth."
+++

Every trade has two sides. The **maker** left an order waiting in the book. The **taker** came along and traded against it. The exchange charges them fees.

So who ends up ahead? And how much does being fast help?

I built [mm-latency-lab](https://github.com/oxarbitrage/mm-latency-lab), a simulator in Rust, to find out. It replays 13 days of Bitstamp order books that I recorded in November 2026. The short answers:

- **Who gets the money:** at public fees, the exchange takes more than makers and takers win from each other.
- **Who gets the trade:** price first, then speed.

* * *

## Follow the money

This part has no bots in it, only the 287,000 real trades in the recording. For each one, I look at the market price 10 seconds later. If the maker bought and the price is now higher, the maker is ahead and the taker is behind by the same amount.

Per 10,000 traded (euros, or dollars for EUR/USD):

| Market | Makers, before fees | Takers, before fees | Exchange, at its lowest public fees |
|---|---:|---:|---:|
| BTC/EUR | +0.5 ± 0.4 | −0.5 ± 0.4 | 3.0 |
| ETH/EUR | +0.2 ± 0.6 | −0.2 ± 0.6 | 3.0 |
| SOL/EUR | −1.3 ± 0.2 | **+1.3 ± 0.2** | 3.0 |
| XRP/EUR | −1.7 ± 0.2 | **+1.7 ± 0.2** | 3.0 |
| EUR/USD | +0.4 ± 0.2 | −0.4 ± 0.2 | 0.6 |

On SOL and XRP, takers beat makers. On BTC and ETH it's too close to call. On EUR/USD makers may be slightly ahead, and the exchange's lead there is within the noise.

On the crypto markets, the exchange's share is bigger than any of that. A taker on SOL wins 1.3 and pays 3. And 3 is the cheapest public case, where makers pay nothing and takers pay 0.03 %. That tier needs over a billion dollars of trading a month. If both sides were small retail accounts, the exchange would collect 70.

I can't see what anyone really pays, and some customers pay less than the public fees.

* * *

## Why makers can lose

A maker earns a little on each trade, because they buy just below the market price or sell just above it. Then the price tends to move against them. On SOL, they earn 0.95 and the move costs 2.27.

A fast maker has a better chance of cancelling before that happens. So what is speed worth? Here the bots come in.

This is a simulated bot that always matches the best price, running alone at different delays. The chart compares its trades with the same bot at 1 ms, one second after each trade:

![Line chart: compared with 1 ms, fills on four crypto books get 0.7 to 1.2 basis points worse at 25 ms and then level off. EUR/USD stays nearly flat.](/img/mm-latency.svg)

On the four crypto markets, a 25 ms delay makes each trade 0.7 to 1.2 basis points worse (one basis point is 1 per 10,000). After that the curve levels off: most of the damage is already done. EUR/USD barely moves.

I don't know yet why it levels off there. One guess is that Bitstamp follows faster exchanges, and old orders are taken within a few tens of milliseconds of a move. I haven't tested it.

All delays here are one-way. A bot at 25 ms sees the market 25 ms late, and its orders take another 25 ms to arrive.

* * *

## Speed or price?

Next I raced the bots against each other on BTC/EUR. They see each other's orders and compete for the same trades. Three of the strategies:

- **`join`** matches the best price.
- **`inside`** beats the best price by one tick, unless the gap is already tight. Then it stands back.
- **`fixed`** stays 0.02 % away from the middle of the market.

| Race | Who gets more trades | Share |
|---|---|---:|
| `inside` at 1 ms vs `inside` at 10 ms | the faster one | 74 % |
| `join` at 1 ms vs `join` at 10 ms | the faster one | 62 % |
| `fixed` at 1 ms vs `fixed` at 10 ms | the faster one, just | 58 % |
| `inside` at 50 ms vs `fixed` at 1 ms | **the slower one** | 83 % |
| `join` at 50 ms vs `fixed` at 1 ms | **the slower one** | 79 % |
| `inside` at 10 ms vs `join` at 1 ms | **the slower one**, probably | 55–62 % |

Bots that stay close to the market beat the one that stays far from it. That's almost obvious, but a 49 ms head start doesn't change it. Speed decides between bots that follow the same rule: between two `inside` bots, being 1 ms faster gets two out of three trades.

Winning trades isn't winning money, though. These are simple textbook rules, and none of them shows a reliable profit, even before fees. One did look good on the two days I used for tuning: it made 1.3 basis points. On the 13 days I had held back, it lost 0.4.

* * *

## What this doesn't show

- **Who the traders are.** The recording has order numbers, not names. I can say "makers" and "takers", not "big firms".
- **Realised profit.** I compare each trade with the market price a little later. Traders may hedge somewhere I can't see.
- **Other exchanges.** This is one exchange and 13 days.
- **How real traders would react.** In the bot races, the recorded traders ignore my bots, and delays never vary.

The idea that being slow hurts market makers isn't new. [Lehalle and Mounjid](https://arxiv.org/abs/1610.00261) modelled it, and a [recent paper](https://arxiv.org/abs/2609.18019) measures the effect of delay on passive orders in S&P 500 futures.

* * *

## Try it

```sh
git clone https://github.com/oxarbitrage/mm-latency-lab && cd mm-latency-lab
cargo run --release --bin race -- inside:0.5@1 inside:0.5@5 --demo
```

That races two identical bots, one at 1 ms and one at 5 ms, and ends with a table of who got the money. The demo market is synthetic, so it shows how the tool works and says nothing about real markets. You can bring your own data, or write your own strategy as one function.

The [full results](https://github.com/oxarbitrage/mm-latency-lab/blob/main/docs/RESULTS.md) have every number and error bar. I wrote down the [method for the money split](https://github.com/oxarbitrage/mm-latency-lab/blob/main/docs/MONEY.md) before computing any of it.

*Source: my own recordings of Bitstamp's public market data. Bitstamp has no part in this post and doesn't endorse it. Fees are from its schedule valid from 9 July 2026.*
