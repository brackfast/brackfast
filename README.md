# Brackfast

Trading software for discretionary daytraders, with Alpaca or Interactive Brokers.

## Brackfast Charts

**Find the day. Replay it. Trade it.**

A charting program for Windows and Linux. Free beta, on paper accounts.

### [Download Brackfast Charts on brackfast.io](https://brackfast.io/download.html)

- **Find the day:** a historic screener runs your screen over a past period and lists every day a symbol passed it,
  and at what minute.
- **Replay it:** play that day back minute by minute, every chart of the window together, indicators and news up
  to the replay's clock only.
- **Trade it:** brackets and orders from the chart, on a paper account.

![A gap day in replay: 1m, 1D and 15m charts of the same symbol, news up to the replay's clock](charts/img/00-replay.png)

![The historic screener: the symbol-days that passed a gap screen, Sep to Nov](charts/img/00-screener.png)

### The beta

The beta is free and works with **paper accounts only**: no order goes to a real-money account.

**Download:** [brackfast.io](https://brackfast.io/download.html), no sign-up needed.

### User guide

1. [Getting started](https://brackfast.io/docs/01-getting-started.html): download, first start, the gateway, settings
2. [Layouts and charts](https://brackfast.io/docs/02-layouts-and-charts.html): windows, the grid, timeframes, Go to, sync, time zones
3. [Drawings](https://brackfast.io/docs/03-drawings.html): the tools and their keys, a drawing's settings, drawings across timeframes, the list
4. [Indicators](https://brackfast.io/docs/04-indicators.html): adding them, their settings, the legend, the Data Table, the 53 built-in ones
5. [Watchlists and Monitor cell](https://brackfast.io/docs/05-watchlists-and-monitor.html): the panel, sections, charts linked to a list, the Monitor's columns
6. [Live screener](https://brackfast.io/docs/06-live-screener.html): a screen's steps, rules and indicators, Run and refresh, the result as a watchlist
7. [Historic screener](https://brackfast.io/docs/07-historic-screener.html): a screen over the past, a day in the chart
8. [News and calendars](https://brackfast.io/docs/08-news-and-calendars.html): the News cell and its classes, the economic, IPO and earnings calendars
9. [Replay](https://brackfast.io/docs/09-replay.html): the clock, speeds, a minute in four steps
10. [Your own scripts](https://brackfast.io/docs/10-your-own-scripts.html): indicators and strategies in Python, from the examples
11. [Trading from the chart](https://brackfast.io/docs/11-trading-from-the-chart.html): paper accounts, the trading panel, brackets, orders, the account

The brokers: [Alpaca](https://brackfast.io/docs/alpaca.html) and [Interactive Brokers](https://brackfast.io/docs/interactive-brokers.html). For scripts: the
[Script reference](https://brackfast.io/docs/script-reference.html), every command a script can use.

## About this repository

[![The launch video of Brackfast Charts on YouTube (2 minutes)](charts/img/00-video.png)](https://youtu.be/6VRtVRtm9zE)

Brackfast's front page on GitHub. The download, the user guide and the FAQ are on [brackfast.io](https://brackfast.io).
**The code of Brackfast Charts is not public:** it is proprietary software under its beta license. The code that is:
the Brackfast Gateway (open source, MIT), below.

## Brackfast Gateway

The program between the Brackfast apps and your broker (Alpaca, or Interactive Brokers through IB Gateway or TWS).
It runs on your computer, and Brackfast Charts brings it along. Open source (MIT):
[github.com/brackfast/brackfast-gateway](https://github.com/brackfast/brackfast-gateway).

---

Charts and indicators are no advice. Trading involves risk of loss.
