Ranks, cycles and schedules: changes of order, seasonal patterns, prices, and things that start and end. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Slope chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/slope.md)

How did each entity's value or rank change between two points in time? Excels at: showing who went up, who went down, and by how much, with every entity named. The picture: turnout in five districts at two elections, one line per district.

![Slope chart](images/slope.png)

```sh
python scripts/cw.py build --chart slope --target vega-lite --data examples/gallery/data/turnout.csv --x election --y turnout --series district --title "Ashby turnout jumped nine points" --source "invented sample data" --out slope.vl.json
python scripts/cw.py render --target vega-lite --in slope.vl.json --out slope.png --scale 1.2
```

**Formula.** Each entity is a segment from `(t_0, a_i)` to `(t_1, b_i)`. Its slope is `(b_i - a_i) / (t_1 - t_0)`: steeper means a bigger change, and crossing lines mean a change of order.

**Notes.** Family: change-over-time. Not for: more than three periods: the chart is a `line` chart; use it or `bump`. Instead: gap between two values per entity, horizontal layout with more room for labels: `dumbbell`. Evidence: high. Reads well up to about 15 series and about 2 categories. Native in vega-lite, matplotlib, observable-plot. Approximate in mermaid, plotly, chartjs, echarts, pptx.

## [Bump chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/bump.md)

How did the rank order of a set of entities change across several periods? Excels at: crossing lines make every overtaking event visible; a flat line says "held its place". The picture: five teams' league positions after each of five rounds, first place on top.

![Bump chart](images/bump.png)

```sh
python scripts/cw.py build --chart bump --target vega-lite --data examples/gallery/data/league.csv --x round --y rank --series team --title "Herons climbed from third to first" --source "invented sample data" --out bump.vl.json
python scripts/cw.py render --target vega-lite --in bump.vl.json --out bump.png --scale 1.2
```

**Formula.** For each period the values are ranked: `rank_i(t) = 1 + count(j : v_j(t) > v_i(t))`. The line joins `(t, rank_i(t))` on a reversed axis, so rank 1 is at the top and sizes of gaps are dropped.

**Notes.** Family: change-over-time. Not for: magnitude matters: rank 1 and rank 2 may differ by a hair or by a mile; a bump hides it. Use `line` of the values, or a bump with line width by value. Instead: two periods: `slope`. Evidence: medium. Reads well up to about 10 series. Native in matplotlib. Approximate in vega-lite, plotly, chartjs, echarts, observable-plot.

## [Connected scatterplot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/connected-scatter.md)

How did two measures move together over time, and along what path? Excels at: showing loops, reversals and regime changes that two separate lines hide. The picture: unemployment against inflation for eight years, the points joined in year order.

![Connected scatterplot](images/connected-scatter.png)

```sh
python scripts/cw.py build --chart connected-scatter --target vega-lite --data examples/gallery/data/phillips.csv --x unemployment --y inflation --series year --title "Inflation spiked in 2022, then eased as unemployment crept up" --source "invented sample data" --out connected-scatter.vl.json
python scripts/cw.py render --target vega-lite --in connected-scatter.vl.json --out connected-scatter.png --scale 1.2
```

**Formula.** Points `(x(t_i), y(t_i))` are joined in time order `t_1 < t_2 < ...`, not in x order. Each segment is the move `(x_(i+1) - x_i, y_(i+1) - y_i)` between two periods.

**Notes.** Family: change-over-time. Not for: general audiences with no time to study it: readers misread direction and speed without annotation (Haroz, Kosara and Franconeri 2016). Instead: values by date for two measures: two `line` panels sharing the x axis, or both indexed to 100 on one chart. Evidence: medium. Reads well up to about 3 series. Native in vega-lite, plotly, chartjs, matplotlib, observable-plot. Approximate in echarts, plantuml.

## [Cycle plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/cycle-plot.md)

Is there a seasonal pattern, and is each season's level rising or falling across the years (or weeks)? Excels at: exposing a change in seasonality, such as "September attendance has fallen every year while July held", which is invisible in a multi-line chart (Robbins 2008). The picture: five years of quarterly sales regrouped so that each quarter has its own small line, with that quarter's mean dashed.

![Cycle plot](images/cycle-plot.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/cycle-plot.py --out cycle-plot.png
```

The source is [examples/gallery/src/cycle-plot.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/cycle-plot.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** The series `y(year, season)` is regrouped by season: panel s plots `y(year, s)` against year and draws that season's mean `m_s = (1 / Y) * sum_year y(year, s)`. The season effect is `m_s` minus the overall mean.

**Notes.** Family: change-over-time. Not for: the period is unknown or irregular: the plot requires the season to be fixed in advance; run an autocorrelation check first. Instead: only the seasonal shape matters, not the change across cycles: a `line` chart with one line per year (seasonal plot) or a `radar` when the audience expects a clock face. Evidence: medium. Reads well up to one series and about 12 categories. Native in matplotlib. Approximate in vega-lite, plotly, chartjs, echarts, pptx, xlsx, gsheets, observable-plot.

## [Calendar heatmap](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/calendar-heatmap.md)

Which days, weeks or months were high or low across a year or more? Excels at: pattern recognition across the calendar structure; the eye reads rows (weekdays) and columns (weeks) simultaneously. The picture: daily step counts for 26 weeks, one column per week and one row per weekday.

![Calendar heatmap](images/calendar-heatmap.png)

```sh
python scripts/cw.py build --chart calendar-heatmap --target vega-lite --data examples/gallery/data/steps.csv --x date --y steps --title "Weekend steps run higher all spring" --source "invented sample data" --out calendar-heatmap.vl.json
python scripts/cw.py render --target vega-lite --in calendar-heatmap.vl.json --out calendar-heatmap.png --scale 1.2
```

**Formula.** The cell for date `d` sits at column `week(d)` and row `weekday(d)`, and its colour is `c(v_d)` on a single-hue ramp.

**Notes.** Family: change-over-time. Not for: reading values: colour is the least accurate encoding (Cleveland and McGill 1984); pair with a table or tooltips. Instead: trend over the year: `line`. Evidence: low. Reads well up to one series. Native in vega-lite, matplotlib, echarts, observable-plot. Approximate in plotly, chartjs.

## [Candlestick chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/candlestick.md)

What were the open, high, low and close of a traded price in each period? Excels at: four numbers per period in one glyph, direction by colour, all on one price scale. The picture: thirty trading days of an invented share, one candle per day.

![Candlestick chart](images/candlestick.png)

```sh
python scripts/cw.py render --target vega-lite --in examples/gallery/src/candlestick.vl.json --out candlestick.png --scale 1.2
```

The source is [examples/gallery/src/candlestick.vl.json](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/candlestick.vl.json), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** For each day the thin line runs from `low` to `high` and the body from `open` to `close`. The body's colour is the sign of `close - open`.

**Notes.** Family: change-over-time. Not for: general audiences or a narrative about the level: a `line` of the close is read faster and more accurately. Instead: closing level over time: `line`. Evidence: low. Reads well up to one series. Native in vega-lite, plotly, matplotlib, echarts, gsheets. Approximate in chartjs, xlsx, observable-plot.

## [Gantt chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/gantt.md)

Which tasks run when, for how long, and which depend on which? Excels at: duration and overlap read as bar length and alignment on one time axis; the standard form that every project reader recognises. The picture: six tasks of a project as bars from their start date to their end date, with a line for today.

![Gantt chart](images/gantt.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/gantt.py --out gantt.png
```

The source is [examples/gallery/src/gantt.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/gantt.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Task i is a bar from `start_i` to `end_i` on a time axis, so its length is the duration `end_i - start_i`. Two tasks overlap when `start_a < end_b` and `start_b < end_a`.

**Notes.** Family: change-over-time. Not for: historical events without a plan structure: a `timeline`. Instead: events and eras without dependencies: `timeline`. Evidence: low. Reads well up to about 30 categories. Native in mermaid, plotly, matplotlib, plantuml. Approximate in vega-lite, chartjs, echarts, observable-plot.

## [Timeline](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/timeline.md)

When did events happen, in what order, and how long did periods last? Excels at: order and duration read directly from position and length on a time axis. The picture: eight dated events in a product's first two years on one time axis.

![Timeline](images/timeline.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/timeline.py --out timeline.png
```

The source is [examples/gallery/src/timeline.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/timeline.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Each event is a mark at `x = date_i` on a single time axis. Only the order and the gaps `date_(i+1) - date_i` carry information; the height of a label is only there to keep labels apart.

**Notes.** Family: change-over-time. Not for: any quantity per period: that is a `line`, `column` or `step` chart, not a timeline. Instead: scheduled work with dependencies: `gantt`. Evidence: low. Reads well up to about 30 categories. Native in mermaid, plotly, matplotlib, observable-plot. Approximate in vega-lite, chartjs, echarts, plantuml.
