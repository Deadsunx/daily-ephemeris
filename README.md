# Daily Data Archive 🌍

A small project that builds a **growing dataset** by fetching four free sources
every single day and archiving them — all automatically via a scheduled
[GitHub Actions](https://docs.github.com/actions) workflow.

Because the automation runs on **GitHub's servers**, the daily commit happens
whether my laptop is on or off.

**🌐 Live page → https://deadsunx.github.io/daily-ephemeris/**
_(the "Ephemeris" — a daily record of sky, market, word & road)_

## What it collects each day

| # | Source | Provider |
| - | ------ | -------- |
| 1 | Crypto prices (BTC / ETH / SOL) | CoinGecko |
| 2 | Quote of the day | ZenQuotes |
| 3 | Astronomy Picture of the Day | NASA APOD |
| 4 | Top car-news headline | Car-news RSS feed |

## How it works

1. `.github/workflows/daily.yml` runs [`daily_update.py`](daily_update.py) once a day.
2. The script saves a dated snapshot to [`archive/`](archive), appends crypto
   prices to [`data/crypto.csv`](data/crypto.csv), and refreshes the block below.
3. It commits and pushes **as me**, so it counts toward my contribution graph.

## Run it locally

```bash
python daily_update.py
```

Only the Python standard library is used — nothing to install.

<!-- LATEST:START -->
### 📅 Latest snapshot — 2026-12-19

> *"Others have seen what is and asked why. I have seen what could be and asked why not"* — **Pablo Picasso**

**Crypto (USD)**

| Coin | Price | 24h |
| --- | --- | --- |
| Bitcoin | $46,956 | +5.51% |
| Ethereum | $1,565.65 | +9.56% |
| Solana | $60.15 | +8.98% |

**🚗 Car news:** [Bugatti Found A Clever Way To Hide The Tourbillon's Entire Sound System](https://www.motor1.com/news/819441/bugatti-tourbillon-door-panels-music/)

**📜 On this day, 653:** Pope Martin I, having been abducted by Byzantine authorities from Rome for his opposition to Monothelitism, is tried in Constantinople. — [Pope Martin I](https://en.wikipedia.org/wiki/Pope_Martin_I)

<!-- LATEST:END -->
