Trends over time: lines, areas, steps and their compact forms for a value that changes with time. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Line chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/line.md)

How does a value change over time, and how do a few series compare as they change? Excels at: showing slope and shape at a glance; the eye reads slope and crossing points quickly (Franconeri et al. 2021). The picture: monthly site visits for 2026, one point per month, with the y axis starting near the lowest value.

![Line chart](images/line.png)

```sh
python scripts/cw.py build --chart line --target vega-lite --data examples/gallery/data/visits.csv --x date --y visits --title "Visits climbed through the autumn" --source "invented sample data" --out line.vl.json
python scripts/cw.py render --target vega-lite --in line.vl.json --out line.png --scale 1.2
```

**Formula.** Each point sits at `(t_i, y_i)` and neighbours are joined by straight segments, so the slope of a segment is the rate of change `(y_(i+1) - y_i) / (t_(i+1) - t_i)`. The y axis need not start at zero, because position is read, not length.

**Notes.** Family: change-over-time. Not for: categories with no order (products, countries): a line implies continuity that does not exist; use a bar or dot plot. Instead: few periods, discrete totals: `column` (bar over time). Evidence: high. Reads well up to about 5 series. Native in mermaid, vega-lite, plotly, chartjs, matplotlib, terminal, echarts, pptx, quickchart, xlsx, gsheets, observable-plot, plantuml. Note 2026-09-18: prefer end labels over a legend when there are three series or fewer.

## [Area chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/area.md)

How does the volume of one measure change over time? Excels at: giving weight to a single trend; the filled shape reads as "amount" where a bare line reads as "level". The picture: a running total of members by month, filled down to zero.

![Area chart](images/area.png)

```sh
python scripts/cw.py build --chart area --target vega-lite --data examples/gallery/data/signups.csv --x date --y members --title "Membership passed 3,800 by December" --source "invented sample data" --out area.vl.json
python scripts/cw.py render --target vega-lite --in area.vl.json --out area.png --scale 1.2
```

**Formula.** The top edge is the line `(t_i, y_i)` and the fill runs from `0` to `y_i`, so the shaded area between two dates is about `sum(y_i * dt)`. The baseline must be zero for the area to mean anything.

**Notes.** Family: change-over-time. Not for: several series: overlapping fills occlude each other and stacked fills change the reading (see `stacked-area`); for 2 or more independent series use `line`. Instead: level rather than volume, or more than one series: `line`. Evidence: medium. Reads well up to one series. Native in vega-lite, plotly, chartjs, matplotlib, terminal, echarts, pptx, quickchart, xlsx, gsheets, observable-plot, plantuml.

## [Column chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/column.md)

How much was there in each period, and how do the totals compare period to period? Excels at: comparing totals across a handful of periods; the eye reads length from a shared baseline more accurately than any encoding except position (Cleveland and McGill 1984). The picture: orders for eight quarters as vertical bars in time order.

![Column chart](images/column.png)

```sh
python scripts/cw.py build --chart column --target vega-lite --data examples/gallery/data/orders.csv --x quarter --y orders --title "Orders peak in the fourth quarter" --source "invented sample data" --out column.vl.json
python scripts/cw.py render --target vega-lite --in column.vl.json --out column.png --scale 1.2
```

**Formula.** Bar height `h_i = k * v_i` from a zero baseline, one bar per period, kept in period order. Two bars compare as `h_a / h_b = v_a / v_b` only when the axis starts at zero.

**Notes.** Family: change-over-time. Not for: many periods (dozens of days, hundreds of points): the columns become a picket fence; use `line` or `area`. Instead: many periods or a trend message: `line`. Evidence: high. Reads well up to about 3 series and about 12 categories. Native in mermaid, vega-lite, plotly, chartjs, matplotlib, terminal, echarts, pptx, quickchart, xlsx, gsheets, observable-plot, plantuml.

## [Step chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/step.md)

When did a level change, and what was it in between? Excels at: honesty about what happened between observations; the flat tread says "nothing changed here". The picture: an interest rate that holds its level until the next decision.

![Step chart](images/step.png)

```sh
python scripts/cw.py build --chart step --target vega-lite --data examples/gallery/data/rate.csv --x date --y rate --title "The rate fell in six quarter-point steps" --source "invented sample data" --out step.vl.json
python scripts/cw.py render --target vega-lite --in step.vl.json --out step.png --scale 1.2
```

**Formula.** The value holds until the next change: `y(t) = y_i` for `t_i <= t < t_(i+1)`, drawn as a horizontal run and then a vertical jump of `y_(i+1) - y_i`.

**Notes.** Family: change-over-time. Not for: continuously varying measurements sampled regularly (temperature, traffic): the treads suggest false constancy; use `line`. Instead: continuous change: `line`. Evidence: high. Reads well up to about 4 series. Native in vega-lite, plotly, chartjs, matplotlib, terminal, echarts, quickchart, gsheets, observable-plot. Approximate in mermaid, pptx, xlsx, plantuml.

## [Stacked area chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/stacked-area.md)

How does a total change over time, and how do its parts contribute? Excels at: showing the total's shape and one baseline component accurately at the same time. The picture: monthly visits split into three channels stacked on one another.

![Stacked area chart](images/stacked-area.png)

```sh
python scripts/cw.py build --chart stacked-area --target vega-lite --data examples/gallery/data/channels.csv --x date --y visits --series channel --title "Search still brings most visits" --source "invented sample data" --out stacked-area.vl.json
python scripts/cw.py render --target vega-lite --in stacked-area.vl.json --out stacked-area.png --scale 1.2
```

**Formula.** Series k is drawn between `base_k(t) = y_1(t) + ... + y_(k-1)(t)` and `base_k(t) + y_k(t)`. The top edge is the total `sum_k y_k(t)`, and only the bottom series has a flat baseline.

**Notes.** Family: change-over-time. Not for: more than about 4 parts: middle layers become unreadable ribbons (Financial Times: "seeing change in components can be very difficult"). Instead: component shapes matter: `small-multiples` of `line` or `area`, one per part. Evidence: medium. Reads well up to about 4 series. Native in vega-lite, plotly, chartjs, matplotlib, echarts, pptx, xlsx, gsheets, observable-plot, plantuml.

## [Streamgraph](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/streamgraph.md)

How do many components ebb and flow over time, as an overall picture rather than exact values? Excels at: a memorable overview of many changing volumes in one picture. The picture: weekly listening hours for five music genres over a year, stacked around a wandering centre line.

![Streamgraph](images/streamgraph.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/streamgraph.py --out streamgraph.png
```

The source is [examples/gallery/src/streamgraph.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/streamgraph.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** The layers are stacked as in a stacked area, but the baseline moves: `g_0(t) = -(1 / (n + 1)) * sum_i (n - i + 1) * y_i(t)` (the wiggle baseline of Byron and Wattenberg 2008), which keeps the slopes of the layers small. Thickness is the value; position is not.

**Notes.** Family: change-over-time. Not for: any question that needs a value or a comparison between two components: no baseline means no reliable reading of thickness. Instead: total plus a few parts, read accurately: `stacked-area`. Evidence: low. Reads well up to about 20 series. Native in matplotlib, observable-plot. Approximate in vega-lite, plotly, echarts.

## [Range band chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/range-band.md)

What envelope, range or uncertainty surrounds a value as it changes over time? Excels at: keeping uncertainty attached to the line so that a forecast is never read as a fact. The picture: a monthly central value with a shaded band from a low bound to a high bound.

![Range band chart](images/range-band.png)

```sh
python scripts/cw.py build --chart range-band --target vega-lite --data examples/gallery/data/band.csv --x date --y low --y2 high --series mean --title "The forecast range widens little over the year" --source "invented sample data" --out range-band.vl.json
python scripts/cw.py render --target vega-lite --in range-band.vl.json --out range-band.png --scale 1.2
```

**Formula.** The band fills between `lo(t)` and `hi(t)` and the line is the centre `m(t)`. For an interval around a mean the bounds are `m(t) -/+ z * se(t)`; the caption must say which interval it is.

**Notes.** Family: change-over-time. Not for: bands so wide that they cover the whole chart: the message is "we do not know"; say that in words or show the distribution differently. Instead: uncertainty at discrete points rather than along time: `error-bars`, or quantile dot plots when the audience can learn them. Evidence: medium. Reads well up to about 3 series. Native in vega-lite, plotly, chartjs, matplotlib, observable-plot. Approximate in echarts, pptx, xlsx, plantuml.

## [Small multiples](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/small-multiples.md)

How does the same pattern differ across many categories, each shown in its own small panel? Excels at: turning slow cross-series comparison into fast parallel shape recognition; the reader scans the grid like a table. The picture: the same three channels, one small line chart each, side by side.

![Small multiples](images/small-multiples.png)

```sh
python scripts/cw.py build --chart small-multiples --target vega-lite --data examples/gallery/data/channels.csv --x date --y visits --series channel --title "All three channels grew from September" --source "invented sample data" --out small-multiples.vl.json
python scripts/cw.py render --target vega-lite --in small-multiples.vl.json --out small-multiples.png --scale 1.2
```

**Formula.** The rows are split by the panel field into `n` subsets, and each subset is drawn with the same encoding in its own panel, laid out in `ceil(n / columns)` rows. Shared axes make panels comparable; independent axes show each shape.

**Notes.** Family: change-over-time. Not for: few series (2 to 4) that must be compared at the same x: overlay them on one `line` chart. Instead: few series compared at the same x: `line` (overlay). Evidence: medium. Reads well up to about 30 series and about 30 categories. Native in vega-lite, plotly, matplotlib, observable-plot. Approximate in mermaid, chartjs, terminal, echarts.

## [Sparkline](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/sparkline.md)

What is the recent shape of a trend, at a glance, next to the number it belongs to? Excels at: shape without ceremony; no axes, no legend, no title, the height of the surrounding text (Tufte 2006). The picture: thirty days of one measure as a word-sized line with a dot and a label on the last value.

![Sparkline](images/sparkline.png)

```sh
python scripts/cw.py render --target vega-lite --in examples/gallery/src/sparkline.vl.json --out sparkline.png --scale 1.2
```

The source is [examples/gallery/src/sparkline.vl.json](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/sparkline.vl.json), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** The points `(t_i, y_i)` are drawn with the y axis fitted to `[min(y), max(y)]` and no axes, ticks or grid. The reader takes the shape and the last value `y_n`, nothing else.

**Notes.** Family: change-over-time. Not for: reading values or comparing two points: no axis means no numbers; add the first and last value as text or use a `line`. Instead: a single chart with axes: `line`. Evidence: low. Reads well up to one series. Native in vega-lite, plotly, chartjs, matplotlib, terminal, observable-plot, plantuml. Approximate in echarts, pptx, quickchart, gsheets. Note 2026-12-20: Vega-Lite recipe corrected while building the gallery: axis null per channel, since config axis null left the axes drawn.

## [Horizon chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/horizon.md)

How do dozens of series change over time when each can only have a few pixels of height? Excels at: preserving the resolution of a full-height area chart in a fraction of the space (Heer, Kong and Agrawala 2009). The picture: six rooms' temperature differences from normal over 120 hours, each folded into a thin strip.

![Horizon chart](images/horizon.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/horizon.py --out horizon.png
```

The source is [examples/gallery/src/horizon.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/horizon.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** With band height `h`, band b shows `clip(|y| - b * h, 0, h)` for `b = 0, 1, 2`, drawn on top of one another in darker shades, with blue for `y > 0` and red for `y < 0`. A strip one third as tall keeps the same vertical resolution.

**Notes.** Family: change-over-time. Not for: general or one-time audiences: the folded bands need explanation, and the darker-means-higher rule is not intuitive. Instead: few series: `small-multiples` of `line`. Evidence: medium. Reads well up to about 50 series. Native in matplotlib. Approximate in vega-lite, plotly, echarts, observable-plot.
