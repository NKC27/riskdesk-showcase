# RiskDesk

A live portfolio risk and P&L dashboard, the kind of screen a hedge fund trader
or risk manager keeps open all day. Prices stream in, and every number on the
page (P&L, exposure, value at risk, correlations) updates as they move.

**Live demo: [riskdesk-beige.vercel.app](https://riskdesk-beige.vercel.app)**:
it runs entirely in your browser, so there's nothing to install. Give it 30
seconds to collect enough data for the risk panel and the heatmap.

![The RiskDesk dashboard with every panel live](docs/screenshots/dashboard.png)

> This repository is a showcase: screenshots, how it works, and the problems I
> ran into along the way. The source code is in a private repository, and I'm
> happy to share access or walk through it.

---

## Contents

- [Why I built it](#why-i-built-it)
- [How I built it](#how-i-built-it)
- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Problems I hit and how I fixed them](#problems-i-hit-and-how-i-fixed-them)
- [Performance](#performance)
- [Accessibility](#accessibility)
- [Testing and CI](#testing-and-ci)
- [Tech stack](#tech-stack)
- [What I'd do next](#what-id-do-next)

## Why I built it

I wanted a project that matched the day-to-day work of a front-office UI
developer: streaming data, dense tables, charts that have to stay smooth, and
numbers that people make decisions from. So rather than a to-do app, I built
the screen itself: a simulated market of 150 stocks, a book of 60 long and
short positions, and a dashboard that keeps up with thousands of price changes
a second.

I set myself two rules:

1. **It has to stay at 60 frames per second**, even at 5,000 ticks a second.
2. **Every number has to be right and explained.** A risk figure with no time
   horizon or method behind it is worse than no figure at all.

## How I built it

I built RiskDesk with [Claude Code](https://claude.com/claude-code), Anthropic's
AI coding assistant, as a pair programmer. I chose the project and the overall
architecture, approved the plan for each milestone and decided what to keep or
change. Claude wrote most of the code to those plans, writing the tests first,
and checked each feature in the browser. The problems further down came from
running and measuring the app, not from a checklist.

## What it does

| Panel | What you see |
| --- | --- |
| **Header** | Total P&L, day P&L, gross and net exposure, a tick-rate slider (1 to 5,000 ticks/s), the connection status, a light/dark switch and a style picker |
| **P&L over time** | Area chart of total P&L. Drag across the strip underneath to zoom, or use the 1 min / 5 min / All buttons |
| **Net exposure by sector** | Long minus short per sector, with gross exposure as a faint bar behind |
| **Sector correlation** | An 8 × 8 heatmap of how sectors move together |
| **Risk** | 1-minute 95% VaR, annualised volatility, beta to the market, and maximum drawdown |
| **Positions** | A live grid: price, % change, P&L, day P&L and weight for every position, with cells that flash green when they rise and red when they fall |

### Risk panel and sector correlation

![Sector correlation heatmap and risk panel](docs/screenshots/risk-and-correlation.png)

High-sensitivity sectors like Technology and Financials cluster together;
Utilities and Healthcare sit apart. The risk panel says what each number is
based on.

### Positions at 5,000 ticks a second

![Positions grid flashing at 5,000 ticks per second](docs/screenshots/blotter-5000.png)

Each outlined cell has just changed: green for up, red for down. The ▲/▼
arrows carry the same information for anyone who can't tell the colours
apart.

### Zooming the P&L chart

![P&L chart zoomed to the last minute](docs/screenshots/pnl-zoom.png)

The 1 min / 5 min windows follow the live data. You can also drag across the
strip at the bottom.

### Sector exposure and the phone layout

<p>
<img src="docs/screenshots/exposure.png" alt="Net exposure by sector" width="58%">
&nbsp;
<img src="docs/screenshots/mobile.png" alt="The dashboard on a phone" width="30%">
</p>

### Light and dark, in three styles

The header has two switches: light or dark, and a style (Clean, Glass or
Vibrant). Any style works with either theme, and both choices are remembered.

![The dashboard in the light theme](docs/screenshots/dashboard-light.png)

**Glass**: frosted, see-through panels over a soft gradient, with a glow on
the P&L line.

![The dashboard in the Glass style](docs/screenshots/dashboard-glass.png)

**Vibrant**: solid panels with bold colour, gradient stripes on the KPI cards
and its own heatmap palette.

![The dashboard in the Vibrant style](docs/screenshots/dashboard-vibrant.png)

Every colour is a CSS variable, and I pointed the grid at the same variables,
so switching is a single change on the page and nothing has to re-render. I
checked all six combinations for colour contrast. Glass was the tricky one: an
accessibility checker can't measure text over a blurred gradient, so I tested
it against the strongest colour in the gradient instead. That showed the grid
was painting the see-through panel colour three extra times, which washed out
the red and green text. I made the grid's own layers transparent and
darkened two colours. Every combination still runs at 60 fps at 5,000 ticks a
second.

### Real market data, on my machine

Run locally with a free Twelve Data key, a **Data: Real · Simulated** switch
appears. Real mode replays the last complete US trading day, using real
one-minute prices for 40 large US stocks, at one trading minute per second.
Twelve Data's free plan is for personal use only and can't be shown on a public
website, so the hosted demo stays simulated and this README has no screenshot
of it. I can show it live in an interview.

## How it works

```mermaid
flowchart TB
    subgraph Source["Price source: one or the other"]
        direction LR
        W["Web Worker<br/>market simulator<br/>(hosted demo)"]
        S["Node server<br/>same simulator<br/>over WebSocket<br/>(validated with zod)"]
    end
    B["Tick buffer<br/>flushed once per animation frame"]
    R["Redux store<br/>prices and history"]
    M["Memoised selectors<br/>positions, totals, exposure, risk"]
    U["React UI<br/>D3 charts and AG Grid"]
    W --> B
    S --> B
    B --> R --> M --> U
    U -. "tick rate" .-> Source
```

**One simulator, two places to run it.** The market simulator lives in a
shared TypeScript package. Locally it runs on a Node server and streams over a
WebSocket. For the hosted demo the same code runs in a Web Worker, so the
public site needs no back end and the simulation never competes with rendering.

**A believable market.** Prices follow geometric Brownian motion (the standard
random-walk model for stock prices). Each move mixes three shocks:
- a market-wide one
- one for the stock's sector
- one for the stock itself

Each sector has its own sensitivity to the market: Technology 0.75 down to
Utilities 0.25. That's what gives the correlation heatmap real structure
instead of noise. The demo runs at 60× speed, so one second on screen is one
trading minute.

**Keeping up with the feed.** Prices can arrive 5,000 times a second, but a
screen only redraws 60 times a second. Incoming ticks go into a buffer that's
flushed into the Redux store once per animation frame, about 83 ticks merged
into one update, so React renders at most once a frame. Everything else is
derived with memoised selectors, so a calculation only reruns when its inputs
change. The risk maths depends on the history, which changes once a second,
not on every tick.

**The risk numbers.** All of the maths lives in plain, tested functions:
- **VaR 95%, 1 minute**: historical simulation. Sort every one-minute P&L
  change seen so far and read off the worst 5%. One minute in 20 should lose
  more than this.
- **Volatility**: the standard deviation of returns on gross exposure, scaled
  to a year with the square root of time (252 days × 390 minutes).
- **Beta to market**: how much the book moves for a 1% move in the market.
  The book is mostly hedged (net is about a quarter of gross), so it should
  sit well below 1, and it does.
- **Max drawdown**: the biggest fall from a running peak in P&L.
- **Correlation**: Pearson correlation of each pair of sectors' returns.

Each one is checked against numbers I worked out by hand; for example, the VaR
of [−10, −5, 0, 5, 10] at 95% is 9.

**Charts.** D3 does the maths (scales, paths, the zoom brush), and React
renders the SVG, so the charts follow the same rendering model as everything
else. The grid is AG Grid, given a stable id per row so it only updates the
cells that changed.

## Problems I hit and how I fixed them

These are the ones that taught me the most. There's more detail in
[docs/issues-and-fixes.md](docs/issues-and-fixes.md).

1. **The correlation heatmap was nearly flat, and faster ticking made the
   market riskier.** In my first simulator a price only moved when its stock
   ticked. That meant the market-wide shock barely reached anything, so
   Technology and Financials showed a correlation of 0.08, and turning up the
   tick rate made volatility jump, which makes no sense. I changed it so every
   price moves continuously in time and a tick just publishes the latest
   price. The tick rate now changes how often you see prices, not how risky
   they are, and a test proves it. Technology–Financials went to about 0.66.

2. **I built a Sharpe ratio, then took it out.** Measured over a few minutes,
   it came out at numbers like 140. That's technically calculated and
   completely meaningless: over such a short window the estimate is almost
   pure noise. I replaced it with beta to the market, which is stable over
   short windows and something a risk manager actually uses.

3. **The first download was 1.8 MB.** I measured where it came from before
   changing anything. The fixes:
   - Register only the AG Grid features I use.
   - Lazy-load the grid so the charts paint first.
   - Only load the validation library in the mode that needs it.

   The JavaScript needed before the first paint went from 522 kB to 118 kB
   (gzipped), 77% less.

4. **Colour contrast failures.** An accessibility checker flagged the heatmap
   (white text on bright blue was 3.8:1, below the 4.5:1 minimum) and cells
   caught mid-flash. I darkened the palette and checked every shade
   numerically. I also changed the flash to a faint fill with an outline. A
   test now fails if the palette ever drops below 4.5:1.

5. **The zoom only worked with a mouse.** Dragging a brush across a chart is
   impossible from a keyboard, so I added 1 min / 5 min / All buttons that
   follow the live data.

6. **The frame rate looked terrible, but the app was fine.** My first
   measurement said 5 fps. It turned out the browser tab was hidden, and
   browsers throttle background tabs. Measured properly, it was 60 fps. Since
   then I always check the measuring conditions before trusting a number.

7. **"-$0" on screen.** A tiny negative P&L like −0.3 rounds to "$0" but kept
   its minus sign and red colour. I now round first and decide the sign from
   the rounded value.

8. **One flash colour for everything.** AG Grid's built-in flash looks the same
   whether a price went up or down, so I wrote my own: green for up, red for
   down, with the ▲/▼ arrows still there for anyone who can't tell the colours
   apart.

## Performance

Measured on the live production build in Chrome, with all six panels running:

| Tick rate | Frames per second | Worst frame | Long tasks (>50 ms) |
| --- | --- | --- | --- |
| 50 / s | 60 fps | 19 ms | 0 |
| 5,000 / s | 60 fps | 18 ms | 0 |

| | Before | After |
| --- | --- | --- |
| JavaScript before first paint (gzipped) | 522 kB | 118 kB |
| Memory after 70 s at full speed | | 31 MB, flat (history is capped at 15 minutes) |

## Accessibility

- Checked with axe-core: no violations on the live page in any of the six theme and style combinations,
  including colour contrast, and an automated axe check runs in CI.
- Direction is never shown by colour alone: values carry ▲/▼ and a sign.
- The P&L chart can be zoomed from the keyboard.
- Charts have text descriptions ("Total P&L +$51,070, ranging from … over the
  last 59 seconds") for screen readers.
- The heatmap is a real table with row and column headers, so a screen reader
  can move through it cell by cell.
- People who turn on the system's "reduce motion" setting get no flashing.

## Testing and CI

- **159 automated tests** across the three packages: the risk maths against
  hand-worked values, the simulator, the WebSocket server, the Redux store and
  selectors, and the React components.
- Tests were written before the code for each feature.
- **GitHub Actions** runs lint, type checks, tests and a production build on
  every push. Vercel redeploys the demo on every push to `main`.

## Tech stack

| Area | Choice |
| --- | --- |
| Language | TypeScript (strict) |
| UI | React 19, Vite, Inter (self-hosted), CSS variables for theming |
| State | Redux Toolkit with memoised selectors |
| Charts | D3 (scales, shapes, brush) rendered through React |
| Grid | AG Grid Community |
| Real time | WebSockets (`ws`) and Web Workers |
| Validation | zod, at the network boundary |
| Server | Node 22 |
| Testing | Vitest, Testing Library, axe-core |
| Tooling | pnpm workspaces (monorepo), ESLint, Prettier, GitHub Actions, Vercel |

The code is a monorepo with three packages:
- `apps/web`: the dashboard
- `apps/server`: the WebSocket server
- `packages/shared`: the simulator, message formats and risk maths, used by
  both

## What I'd do next

- Stress tests and scenarios: "what if Technology falls 10%?"
- Position limits with alerts when exposure breaches them.
- A historical replay mode, so the same session can be played back.
- End-to-end browser tests with Playwright.

---

*Built in December 2026. All companies and prices are simulated; nothing here
is real market data or investment advice.*
