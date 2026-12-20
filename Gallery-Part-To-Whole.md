Part to whole: how a total splits into parts. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Pie chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/pie.md)

How big is each slice of one whole, and do a few slices together make a majority? Excels at: a single rough share, a quarter or a half seen instantly against the circle. The picture: three answers to one survey question as slices of a circle.

![Pie chart](images/pie.png)

```sh
python scripts/cw.py build --chart pie --target vega-lite --data examples/gallery/data/answers.csv --x answer --y people --title "A clear majority said yes" --source "invented sample data" --out pie.vl.json
python scripts/cw.py render --target vega-lite --in pie.vl.json --out pie.png --scale 1.2
```

**Formula.** Slice angle `theta_i = 360 * v_i / sum(v)` degrees, so the share is `p_i = v_i / sum(v)` and the slices add up to one whole.

**Notes.** Family: part-to-whole. Not for: more than five slices, or several slices of similar size: readers cannot rank them; use a sorted `bar`. Instead: ranking or precise comparison of parts: `bar` sorted by value; `lollipop` for many parts. Evidence: medium. Reads well up to about 5 categories. Native in mermaid, vega-lite, plotly, chartjs, matplotlib, echarts, pptx, quickchart, xlsx, gsheets. Note 2026-09-18: two-slice pies are fine when the question is whether one part is a majority; don't downgrade to a single stat or bar just because there are only two slices. Note 2026-09-18: label slices directly, never with a legend; readers should never have to hunt between a slice and a colour key. Note 2026-09-18: Sort slices largest first, starting at 12 o'clock.

## [Donut chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/donut.md)

How big is each slice of one whole, with a headline figure in the centre? Excels at: one number plus its composition in the space of a tile; the hole gives the headline a home the pie lacks (FT). The picture: sessions by device as a ring with a hole in the middle.

![Donut chart](images/donut.png)

```sh
python scripts/cw.py build --chart donut --target vega-lite --data examples/gallery/data/devices.csv --x device --y sessions --title "Phones bring six sessions in ten" --source "invented sample data" --out donut.vl.json
python scripts/cw.py render --target vega-lite --in donut.vl.json --out donut.png --scale 1.2
```

**Formula.** Arc angle `theta_i = 360 * v_i / sum(v)` degrees, the same as a pie. The hole of radius `r_inner` removes the centre, so the share is read from arc length `r * theta_i`.

**Notes.** Family: part-to-whole. Not for: everything that rules out a pie: more than five slices, similar slices, several donuts side by side, change over time, parts that do not sum to a whole. Instead: no headline number needed: `pie` (identical accuracy). Evidence: medium. Reads well up to about 5 categories. Native in vega-lite, plotly, chartjs, matplotlib, echarts, pptx, quickchart, xlsx, gsheets. Approximate in mermaid.

## [Stacked bar chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/stacked-bar.md)

How big is each total, and how does it split into a few parts? Excels at: totals with an approximate composition; one glance gives the ranking of totals and the size of the baseline segment. The picture: the same sales with the three products stacked into one bar per region.

![Stacked bar chart](images/stacked-bar.png)

```sh
python scripts/cw.py build --chart stacked-bar --target vega-lite --data examples/gallery/data/sales.csv --x region --y sales --series product --title "The South sells the most in total" --source "invented sample data" --out stacked-bar.vl.json
python scripts/cw.py render --target vega-lite --in stacked-bar.vl.json --out stacked-bar.png --scale 1.2
```

**Formula.** Segment k of bar i runs from `base_ik = v_i1 + ... + v_i(k-1)` to `base_ik + v_ik`. The bar's full height is the total `T_i = sum_k v_ik`.

**Notes.** Family: part-to-whole. Not for: the reader must compare the middle or top segments across bars: their bases float, so those comparisons are slow and inaccurate (Cleveland and McGill 1984). Use a grouped bar, a small multiple per segment, or a split bar. Instead: shares only: `stacked-bar-100`; a single whole with a majority question: `pie` or `donut`. Evidence: medium. Reads well up to about 4 series and about 12 categories. Native in vega-lite, plotly, chartjs, matplotlib, echarts, pptx, quickchart, xlsx, gsheets, observable-plot, plantuml.

## [100% stacked bar chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/stacked-bar-100.md)

What share of each whole does every part take, compared across categories? Excels at: a row of bars whose first and last segments can be compared accurately at a glance; the majority line (50%) is a natural reference. The picture: the same sales as shares, so every bar is the same height.

![100% stacked bar chart](images/stacked-bar-100.png)

```sh
python scripts/cw.py build --chart stacked-bar-100 --target vega-lite --data examples/gallery/data/sales.csv --x region --y sales --series product --title "Coffee is the biggest share only in the East" --source "invented sample data" --out stacked-bar-100.vl.json
python scripts/cw.py render --target vega-lite --in stacked-bar-100.vl.json --out stacked-bar-100.png --scale 1.2
```

**Formula.** Each value becomes a share `p_ik = v_ik / sum_k v_ik`, and segment k runs from `p_i1 + ... + p_i(k-1)` to that plus `p_ik`. Every bar ends at 100%, so totals are no longer shown.

**Notes.** Family: part-to-whole. Not for: totals matter: normalising hides that one bar is ten times another; use `stacked-bar` or add a separate bar of totals. Instead: totals plus mix: `stacked-bar`; two-dimensional shares with meaningful widths: `marimekko`. Evidence: medium. Reads well up to about 4 series and about 12 categories. Native in vega-lite, plotly, echarts, pptx, xlsx, gsheets, observable-plot. Approximate in chartjs, matplotlib, quickchart.

## [Waffle chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/waffle.md)

What share of the whole, in whole percent, does each part take? Excels at: a memorable, countable share for reports, posters and slides; honest about rounding because the units are visible. The picture: how an invented country's electricity is generated, as 100 squares of one percent each.

![Waffle chart](images/waffle.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/waffle.py --out waffle.png
```

The source is [examples/gallery/src/waffle.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/waffle.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A grid of N cells (here 100) in which category i fills `round(N * v_i / sum(v))` cells, one category after another. The reader counts cells: `share = cells / N`.

**Notes.** Family: part-to-whole. Not for: more than three or four parts: the grid becomes a mosaic and counting fails. Instead: precise shares or many parts: `bar` or `stacked-bar-100`. Evidence: low. Reads well up to about 4 categories. Native in observable-plot. Approximate in vega-lite, plotly, chartjs, matplotlib, echarts.

## [Marimekko chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/marimekko.md)

How do shares split by two categorical variables, when the widths also mean the size of each group? Excels at: replacing a pair of charts (a bar of totals and a 100% stacked bar of shares) with one, when the audience is analytical. The picture: four market segments, with column width for the segment's size and stacked height for each brand's share of it.

![Marimekko chart](images/marimekko.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/marimekko.py --out marimekko.png
```

The source is [examples/gallery/src/marimekko.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/marimekko.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Column j has width `w_j = T_j / sum(T)`, with `T_j` the segment total, and inside it segment i has height `h_ij = v_ij / T_j`. The area `w_j * h_ij = v_ij / sum(T)` is that cell's share of the grand total.

**Notes.** Family: part-to-whole. Not for: a general audience without annotation: readers misread widths as a third variable or as time (FT caveat). Instead: totals and shares readable separately: `stacked-bar` (totals) or `stacked-bar-100` with a bar of totals beside it. Evidence: low. Reads well up to about 5 series and about 5 categories. Approximate in vega-lite, plotly, matplotlib, echarts, observable-plot.

## [Funnel chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/funnel.md)

How much drops out at each stage of a fixed sequence? Excels at: naming the leaky stage; it is a sorted bar chart with a familiar silhouette. The picture: visitors remaining at each of five stages of a sign-up flow.

![Funnel chart](images/funnel.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/funnel.py --out funnel.png
```

The source is [examples/gallery/src/funnel.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/funnel.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Stage s is a centred bar of width `c * n_s`. The step conversion is `n_s / n_(s-1)` and the overall conversion is `n_last / n_first`; a value can only fall or stay the same from one stage to the next.

**Notes.** Family: part-to-whole. Not for: stages that are not nested (users can skip or re-enter): the funnel implies containment that does not exist; use a `sankey` for real paths. Instead: analytical audience: horizontal `bar` sorted by stage with conversion labels (the funnel's honest form). Evidence: low. Reads well up to about 2 series and about 7 categories. Native in plotly, echarts. Approximate in vega-lite, chartjs, matplotlib.

## [Venn diagram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/venn.md)

Which sets overlap, and roughly how much do they share? Excels at: making the idea of overlap instantly legible; nothing else says "both" as fast. The picture: 200 survey respondents by which of two streaming services they use.

![Venn diagram](images/venn.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/venn.py --out venn.png
```

The source is [examples/gallery/src/venn.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/venn.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Each set is a circle, and the overlap holds the members of both: `|A or B| = |A| + |B| - |A and B|`. The circles here are a fixed size with the counts printed; a diagram with areas drawn to scale is an Euler diagram.

**Notes.** Family: part-to-whole. Not for: four or more sets: the regions become unreadable shapes and most tools cannot draw them; use an `upset` plot (set-size bars plus an intersection matrix) or a `table`. Instead: counted intersections of many sets: `upset` plot; a sorted `bar` of intersection sizes for few sets. Evidence: low. Reads well up to about 3 series and about 3 categories. Native in mermaid. Approximate in matplotlib. Note 2026-10-17: Mermaid floor corrected from 12.0 to 11.13 (release notes; chartwright-curate R-20261017-1).
