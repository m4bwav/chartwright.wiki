Deviation: differences from zero, a target, a neutral point or an earlier value. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Diverging bar chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/diverging-bar.md)

Which categories are above or below a reference (zero, target, average), and by how much? Excels at: separating winners from losers and ranking the size of each deviation, both read as length from a common baseline. The picture: the yearly price change for eight kinds of spending, rises to the right and falls to the left.

![Diverging bar chart](images/diverging-bar.png)

```sh
python scripts/cw.py build --chart diverging-bar --target vega-lite --data examples/gallery/data/change.csv --x category --y change --title "Energy rose most; phones fell most" --source "invented sample data" --out diverging-bar.vl.json
python scripts/cw.py render --target vega-lite --in diverging-bar.vl.json --out diverging-bar.png --scale 1.2
```

**Formula.** Bar i runs from the reference `r` to `v_i`, so its signed length is `d_i = v_i - r` (here `r = 0`). The side and the colour both carry the sign.

**Notes.** Family: deviation. Not for: all values on one side of the reference: an ordinary `bar`. Instead: everything positive: `bar`. Evidence: high. Reads well up to one series and about 30 categories. Native in vega-lite, plotly, chartjs, matplotlib, observable-plot. Approximate in mermaid, echarts, pptx, quickchart, xlsx.

## [Diverging stacked bar chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/diverging-stacked-bar.md)

How does agreement compare to disagreement across survey items, with the neutral answers centred? Excels at: ranking items by sentiment at a glance, because the two outer segments start on a common line (the centre) and the row order carries the ranking. The picture: answers on a five-point agreement scale to five statements about work.

![Diverging stacked bar chart](images/diverging-stacked-bar.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/diverging-stacked-bar.py --out diverging-stacked-bar.png
```

The source is [examples/gallery/src/diverging-stacked-bar.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/diverging-stacked-bar.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Each row adds up to 100%, and the bar is shifted so that the middle of the neutral answer sits on zero: `left = -(p_1 + p_2 + p_3 / 2)`. Agreement then extends to the right, disagreement to the left, and rows are sorted by `p_4 + p_5`.

**Notes.** Family: deviation. Not for: comparing the middle segments across rows: they float at different offsets and read poorly (the stacked bar problem; Datawrapper 2025). Instead: net score only: `diverging-bar`. Evidence: medium. Reads well up to about 7 series and about 20 categories. Native in plotly, chartjs, matplotlib. Approximate in vega-lite, observable-plot.

## [Waterfall chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/waterfall.md)

How do successive positive and negative contributions build from a starting total to an ending total? Excels at: explaining what drove a change, one contribution at a time, with the totals anchored. The picture: a profit bridge from last year's profit through five signed changes.

![Waterfall chart](images/waterfall.png)

```sh
python scripts/cw.py build --chart waterfall --target vega-lite --data examples/gallery/data/bridge.csv --x step --y change --title "New stores and prices lifted profit; costs took most of it back" --source "invented sample data" --out waterfall.vl.json
python scripts/cw.py render --target vega-lite --in waterfall.vl.json --out waterfall.png --scale 1.2
```

**Formula.** Each floating bar starts where the last one ended: `start_i = a_1 + ... + a_(i-1)` and `end_i = start_i + a_i`. The final end is the total `sum(a)`.

**Notes.** Family: deviation. Not for: contributions with no order or no start and end totals: a sorted `diverging-bar` shows the same signed values more accurately. Instead: unordered signed contributions: `diverging-bar`. Evidence: medium. Reads well up to one series and about 12 categories. Native in vega-lite, plotly, matplotlib, gsheets. Approximate in chartjs, echarts, pptx, quickchart, xlsx, observable-plot.

## [Dumbbell chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/dumbbell.md)

How far apart are two values per category, and which way did each move? Excels at: showing both endpoints and the gap at once, with each read as position on a common scale. The picture: monthly rent in six towns in 2021 and 2026, two dots joined by a line.

![Dumbbell chart](images/dumbbell.png)

```sh
python scripts/cw.py build --chart dumbbell --target vega-lite --data examples/gallery/data/rents.csv --x city --y y2021 --y2 y2026 --title "Harbour rents rose most; Westmoor fell" --source "invented sample data" --out dumbbell.vl.json
python scripts/cw.py render --target vega-lite --in dumbbell.vl.json --out dumbbell.png --scale 1.2
```

**Formula.** Two dots per category at `a_i` and `b_i` on one scale, joined by a segment of length `|b_i - a_i|`. The gap is read directly, and neither dot needs a zero baseline.

**Notes.** Family: deviation. Not for: more than two points per category: connecting three dots makes a false path; use a `dot-plot` with markers or a `line` per category. Instead: two periods with rank crossings to show: `slope`. Evidence: medium. Reads well up to about 2 series and about 30 categories. Native in vega-lite, plotly, matplotlib, observable-plot. Approximate in chartjs, echarts, pptx, quickchart, xlsx.

## [Bullet chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/bullet.md)

How does the actual value compare to its target and to qualitative bands (poor, satisfactory, good)? Excels at: three facts per row (actual, target, band) read in one glance, all as length and position on a common scale (Few 2006). The picture: four measures, each with its actual value, its target mark and a band for the poor range.

![Bullet chart](images/bullet.png)

```sh
python scripts/cw.py build --chart bullet --target vega-lite --data examples/gallery/data/kpis.csv --x kpi --y actual --y2 target --series poor --title "Only margin is ahead of target" --source "invented sample data" --out bullet.vl.json
python scripts/cw.py render --target vega-lite --in bullet.vl.json --out bullet.png --scale 1.2
```

**Formula.** The bar length is the actual value `a`, the tick sits at the target `t`, and the grey band ends at a threshold `q`. Attainment is `a / t`, and the gap to target is `a - t`.

**Notes.** Family: deviation. Not for: no target or thresholds exist: a plain `bar` or `stat-tile`. Instead: no target: `stat-tile` or `bar`. Evidence: medium. Reads well up to one series and about 12 categories. Native in vega-lite, plotly, matplotlib. Approximate in chartjs, echarts, pptx, quickchart, xlsx, observable-plot.
