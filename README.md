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
### 📅 Latest snapshot — 2026-12-29

> *"The difference between winning and losing is most often not quitting."* — **Walt Disney**

**Crypto (USD)**

| Coin | Price | 24h |
| --- | --- | --- |
| Bitcoin | $48,963 | -0.51% |
| Ethereum | $1,572.54 | -0.33% |
| Solana | $59.83 | +0.2% |

**🚗 Car news:** [The Ferrari Enzo's Designer Just Teased His Next Supercar](https://www.motor1.com/news/819826/ken-okuyama-kode28-supercar-prototype-test-photos/)

**📜 On this day, 1094:** Al-Musta'li is installed as Fatimid caliph following the death of his father, Caliph al-Mustansir Billah, resulting in a revolt of his brother Nizar and a split of the Isma'ili movement when Nizar's followers form their Nizari movement. — [Al-Musta'li](https://en.wikipedia.org/wiki/Al-Musta'li)

**🐙 GitHub [@Deadsunx](https://github.com/Deadsunx):** 11 repos · 8 followers

<!-- LATEST:END -->
