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
### 📅 Latest snapshot — 2026-12-01

> *"He who knows how to wait need make no concessions."* — **Sigmund Freud**

**Crypto (USD)**

| Coin | Price | 24h |
| --- | --- | --- |
| Bitcoin | $60,255 | +2.12% |
| Ethereum | $1,676.47 | +1.87% |
| Solana | $73.03 | +2.23% |

**🚗 Car news:** [Nissan Can't Decide What To Call Its Next SUV](https://www.motor1.com/news/817425/nissan-cant-decide-name-new-suv/)

**📜 On this day, 800:** A council is convened in the Vatican, at which Charlemagne is to judge the accusations against Pope Leo III. — [Apostolic Palace](https://en.wikipedia.org/wiki/Apostolic_Palace)

<!-- LATEST:END -->
