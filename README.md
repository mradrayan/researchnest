# ResearchNest

**Quantitative trading research platform** · Dec 2026 to present

**Find out if your trading idea holds up.** Describe an idea in plain words. ResearchNest writes the rules, puts every trade on the chart, and then tries hard to prove the idea wrong.

![A tour of ResearchNest](images/tour.webp)

**The full tour, 48 seconds.** Press play, or [download it in full quality](https://github.com/mradrayan/researchnest/raw/main/tour.mp4).

https://github.com/user-attachments/assets/17d3bd4f-85a6-4f10-9cfd-52dda2bf5a00

> The front page demo runs on sample data. The rest shows one ready-made strategy tested on past QQQ prices, 2016 to 2026. Results are simulated on historical data: no real trades were made, and past results do not predict future ones. ResearchNest is a research and learning tool. It does not place trades or give financial advice.

## At a glance

- Turns plain-English trading ideas into backtested strategies
- AI research assistant with 15 analysis tools, including walk-forward testing, parameter optimization, market regimes and Monte Carlo simulation
- 119M+ one-minute price bars: 98 US stocks and ETFs, more than 10 years
- 9 order flow tools (coming soon to the online version)
- Gamma exposure (GEX) through the day for QQQ and SPY
- Prop firm simulator covering 570+ plans
- 260+ automated tests, and a load test with 100 simulated users

## What it does

### Test an idea on the chart
Pick a ready-made strategy or describe your own. Every entry, exit and stop is drawn on the chart, with costs included.

![Chart with trades](images/chart.png)

Light or dark, and candles in the colors you like.

![White and gray candles](images/chart-gray.png)

### See the whole picture on one page
Profit curve, shuffled runs, prop firm odds and market types side by side.

![Dashboard](images/dashboard.png)

### Try to break it
Eight checks look for the usual ways a backtest fools people, such as too few trades, one lucky trade, or results that vanish when costs double.

![Strategy report](images/report.png)

### Prop firm tester
Simulates 1,000 accounts against a firm's own rules, with fees and payouts counted.

![Prop firm tester](images/prop-firms.png)

### Settings map
Tests many settings and looks for an area that works, not a single lucky number. When nothing is stable, it says so.

![Settings map](images/settings-map.png)

### Share strategies
Publish a strategy, or copy someone else's into your own projects and test it yourself.

![Social](images/social.png)

## How it is made

- **Server:** Python standard library and SQLite
- **Browser:** plain JavaScript, with charts drawn on canvas
- **Safety:** shared strategies run in a locked-down part of the browser that cannot reach the network or the page

I designed and directed this project: I wrote the specifications, and Claude Code implemented them. The source code is not in this repository.
