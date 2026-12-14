# Problems I hit and how I fixed them

A fuller list than the one in the README, roughly in the order I built things.
For each: what went wrong, how I found it, and what I changed.

## The market model

### Faster ticking made the market riskier

**What happened.** In my first simulator a stock's price only moved when it
ticked. Turning the tick rate up from 50 to 5,000 a second made the whole
market noticeably more volatile. More trades shouldn't create more risk.

**How I found it.** The risk panel's volatility figure jumped whenever I moved
the tick-rate slider.

**The fix.** Every price now evolves continuously with the time that has
passed, and a tick simply publishes the latest price. The tick rate changes
how often you see prices, never how risky they are. A test runs the market at
1,000 and 5,000 ticks a second and checks the measured volatility is the same
within a margin.

**Something I learned.** At very low tick rates the measured volatility still
drops a little, because prices you haven't seen for a while look calmer than
they are. That's a real effect in markets, called the Epps effect, which is
why the test compares two rates where prices are fresh.

### The correlation heatmap was nearly flat

**What happened.** Technology and Financials, which should move together,
showed a correlation of 0.08.

**Why.** It was the same cause as above: the market-wide shock only reached the
handful of stocks that happened to tick at that moment.

**The fix.** With continuous prices, every stock feels every market move.
Each sector also got its own sensitivity to the market (Technology 0.75 down
to Utilities 0.25). Technology–Financials now sits around 0.66, and the
high-sensitivity sectors visibly cluster.

### A Sharpe ratio of 140

**What happened.** I built a Sharpe ratio (return per unit of risk), and with a
few minutes of data it showed values like 140.

**Why.** The uncertainty in a Sharpe ratio shrinks only slowly as data
accumulates. From a few minutes of one-second samples, the annualised figure
is mostly noise.

**The fix.** I removed it rather than show a number that looks precise but
isn't. Beta to the market replaced it: it's stable over short windows and
genuinely useful for a hedged book.

## Showing the numbers

### "-$0"

A P&L of −0.3 rounds to "$0" but kept its minus sign and red colour. I now
round first and decide the sign and colour from the rounded value, and there
are tests to stop it coming back.

### "$0.0" on the chart axis

The compact money format ("$1.2M", "$350K") printed zero as "$0.0". Setting the
minimum number of decimal places to 0 fixed it.

### Every risk number needs its time horizon

The demo runs at 60× speed, so one second of samples is one trading minute.
The risk panel says this under the figures, and the VaR is labelled "1 min".
The panel also shows "Collecting data… 12 of 20 samples" until there's enough
history, rather than numbers calculated from three data points.

## The interface

### Bar labels overlapping the bars

In the sector exposure chart, the value labels sat on top of the faint gross
exposure bars. I now place each label just past whichever bar is longer.

### The zoom brush never appeared

The D3 brush was attached in an effect that ran once, while the chart was
still showing "Collecting data…", so there was nothing to attach it to. When
data arrived, the effect didn't run again. I made "is the chart drawn?" part
of the effect's dependencies.

### No row grouping in the grid

I planned to group positions by sector in the grid, then found row grouping
is an AG Grid Enterprise (paid) feature. I used a sector filter column
instead, and the sector exposure chart covers the grouped view.

### The flash didn't show direction

AG Grid's built-in cell flash is the same colour whether a value rises or
falls. I wrote a small cell component that remembers the previous value and
flashes green or red. It works out the direction while rendering rather than
in an effect, so the flash appears in the same frame as the new number.

## Accessibility

### Contrast failures

Running axe-core against the live page found:
- Heatmap cells with white text on bright blue at 3.8:1, below the 4.5:1
  minimum. I darkened both ends of the colour scale, checked every shade in
  between numerically, and added a test that fails if any shade drops below
  4.5:1.
- Cells caught mid-flash: red text on a green flash. Even a 15% fill failed,
  so the flash is now an 8% fill plus a solid outline that doesn't sit behind
  the text.

### Zoom needed a mouse

Dragging a brush can't be done from a keyboard. I added 1 min / 5 min / All
buttons, which follow the live data, with the selected one announced as
pressed.

### Duplicate "status" regions confused the tests

My tests looked for the connection status and found several, because AG Grid
adds its own live regions and the `<output>` element counts as one too. I
scoped the tests to the header and swapped `<output>` for a plain element, so
the page has one status message: the connection status.

## Performance

### The 5 fps that wasn't

My first frame-rate measurement said 5 fps. The browser tab was hidden, and
browsers throttle hidden tabs to save power. In a visible tab it was 60 fps.
Now I check the conditions before I trust a measurement.

### A 1.8 MB first download

I broke the bundle down by package before changing anything: AG Grid, React
and the zod validation library made up most of it. Then:
1. I registered only the AG Grid features the grid uses.
2. I lazy-loaded the grid so the header and charts paint while it downloads.
3. I loaded the WebSocket code only when a server is configured.
4. I stopped validating the worker's messages with zod. Validation belongs
   where data crosses a trust boundary, like the network. The worker runs code
   from the same bundle, so a quick check of the message type is enough. This
   also saves the main thread from parsing up to 500 price updates every
   100 ms.

The JavaScript needed before the first paint went from 522 kB to 118 kB
(gzipped).

## Tooling and deployment

- **Version mismatches.** The testing library's matcher package needed a newer
  major version to work with the latest Vitest, and the ESLint TypeScript
  plugin didn't yet support the newest TypeScript. I pinned TypeScript to a
  version both support rather than fighting the tools.
- **Vercel ignored my config file.** With the project's root set to the web
  app's folder, Vercel never read the `vercel.json` at the repository root. I
  removed it and configured the project in Vercel instead.
- **CI warnings about old Node versions.** I updated the GitHub Actions to
  their current major versions.
