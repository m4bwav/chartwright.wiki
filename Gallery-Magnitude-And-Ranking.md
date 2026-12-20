Magnitude and ranking: how big each thing is, and which is biggest. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Bar chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/bar.md)

How big is each category, and which is largest? Excels at: precise comparison of amounts, because length from a shared zero baseline is read almost as accurately as position (Cleveland and McGill 1984). The picture: cups sold per drink in one week, longest bar first.

![Bar chart](images/bar.png)

```sh
python scripts/cw.py build --chart bar --target vega-lite --data examples/gallery/data/cafe.csv --x drink --y cups --title "Latte and flat white lead the week" --source "invented sample data" --out bar.vl.json
python scripts/cw.py render --target vega-lite --in bar.vl.json --out bar.png --scale 1.2
```

**Formula.** Bar length `L_i = k * v_i` from a zero baseline, sorted so that `v_1 >= v_2 >= ...`. The lie factor `(L_a / L_b) / (v_a / v_b)` is 1 only when the axis starts at zero.

**Notes.** Family: magnitude. Not for: values over continuous time: a `line` shows shape; a bar per period is fine only for a handful of discrete totals (`column`). Instead: few categories in time order: `column`. Evidence: high. Reads well up to one series and about 30 categories. Native in mermaid, vega-lite, plotly, chartjs, matplotlib, terminal, echarts, pptx, quickchart, xlsx, gsheets, observable-plot, plantuml.

## [Lollipop chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/lollipop.md)

How do many categories rank, shown with less ink than bars? Excels at: ranking many items compactly while keeping a visual link between label and value. The picture: average commute in minutes for ten towns, a thin stem and a dot each.

![Lollipop chart](images/lollipop.png)

```sh
python scripts/cw.py build --chart lollipop --target vega-lite --data examples/gallery/data/commute.csv --x city --y minutes --title "Harbour has the longest commute" --source "invented sample data" --out lollipop.vl.json
python scripts/cw.py render --target vega-lite --in lollipop.vl.json --out lollipop.png --scale 1.2
```

**Formula.** A stem runs from `0` to `v_i` and a dot sits at `v_i`, sorted by value. The reading is the dot's position, the same as a bar's end, with less ink.

**Notes.** Family: ranking. Not for: few categories (under about 8): a plain `bar` is clearer and expected. Instead: few categories, amounts from zero: `bar`. Evidence: medium. Reads well up to one series and about 40 categories. Native in vega-lite, matplotlib, observable-plot. Approximate in plotly, chartjs, echarts, pptx, quickchart, xlsx, plantuml.

## [Dot plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/dot-plot.md)

What is each category's value, and how do a few values per category compare, when the baseline need not be zero? Excels at: precise position reading on a common scale, the most accurate encoding (Cleveland and McGill 1984), with the least ink. The picture: an average score per school subject as one dot on a shared scale.

![Dot plot](images/dot-plot.png)

```sh
python scripts/cw.py build --chart dot-plot --target vega-lite --data examples/gallery/data/scores.csv --x subject --y score --title "Art and music score highest" --source "invented sample data" --out dot-plot.vl.json
python scripts/cw.py render --target vega-lite --in dot-plot.vl.json --out dot-plot.png --scale 1.2
```

**Formula.** One dot per category at position `x_i = v_i` on a common scale, sorted by value. Because nothing is drawn as a length, the axis may start anywhere.

**Notes.** Family: magnitude. Not for: a general audience that expects amounts: bars from zero communicate "how much" more directly; a dot plot reads as "where". Instead: amount from zero, few categories: `bar`. Evidence: high. Reads well up to about 4 series and about 40 categories. Native in vega-lite, plotly, matplotlib, observable-plot. Approximate in chartjs, echarts, plantuml.

## [Grouped bar chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/grouped-bar.md)

How do two or three series compare within each category? Excels at: within-group comparison of two adjacent bars, which is fast and accurate (Franconeri et al. 2021). The picture: sales of three products in four regions, the products side by side inside each region.

![Grouped bar chart](images/grouped-bar.png)

```sh
python scripts/cw.py build --chart grouped-bar --target vega-lite --data examples/gallery/data/sales.csv --x region --y sales --series product --title "Bread leads everywhere but the East" --source "invented sample data" --out grouped-bar.vl.json
python scripts/cw.py render --target vega-lite --in grouped-bar.vl.json --out grouped-bar.png --scale 1.2
```

**Formula.** Each category band is split into `m` slots, one per series. Bar `(i, k)`, with k counted from 0, has height `c * v_ik` from zero and sits at `x_i + (k - (m - 1) / 2) * w`, where `w` is the slot width.

**Notes.** Family: magnitude. Not for: more than three series: the eye cannot track which bar is which across groups; facet into `small-multiples` or draw a `dot-plot` with one row per category. Instead: two endpoints per category, gap is the message: `dumbbell`. Evidence: high. Reads well up to about 3 series and about 10 categories. Native in vega-lite, plotly, chartjs, matplotlib, echarts, pptx, quickchart, xlsx, gsheets, observable-plot, plantuml. Approximate in mermaid.

## [Radar chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/radar.md)

What is the profile of one or a few entities across five to ten variables on comparable scales? Excels at: a memorable silhouette for a single entity's profile; recognition rather than measurement. The picture: two phones scored from 0 to 10 on six features, as two polygons.

![Radar chart](images/radar.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/radar.py --out radar.png
```

The source is [examples/gallery/src/radar.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/radar.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Axis k of n points at the angle `theta_k = 2 * pi * k / n`, and a value `v_k` sits at radius `r_k = v_k / v_max`. The enclosed area `(1 / 2) * sin(2 * pi / n) * sum_k r_k * r_(k+1)` depends on the order of the axes, so compare the spokes, not the areas.

**Notes.** Family: magnitude. Not for: more than three entities: overlapping polygons hide each other; use `parallel-coordinates`, a `heatmap`, or `small-multiples` of bars. Instead: precise comparison across variables: `bar` per entity or a `dot-plot` with one row per variable and a marker per entity. Evidence: low. Reads well up to about 3 series and about 10 categories. Native in mermaid, plotly, chartjs, matplotlib, echarts, pptx, quickchart, xlsx. Approximate in vega-lite.

## [Radial bar chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/radial-bar.md)

How do many categories compare in size, drawn around a circle for compactness or cyclical order? Excels at: fitting many bars into a small square and showing periodicity; nothing else. The picture: average rainfall for each month as twelve bars around a circle.

![Radial bar chart](images/radial-bar.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/radial-bar.py --out radial-bar.png
```

The source is [examples/gallery/src/radial-bar.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/radial-bar.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Category k of n sits at the angle `theta_k = 2 * pi * k / n` and its bar runs outward from an inner radius `r_0` to `r_0 + c * v_k`. Outer bars are wider for the same value, so the lengths are not on a common baseline.

**Notes.** Family: magnitude. Not for: any task where the reader compares values: outer bars look longer than inner bars of the same value (arc length grows with radius), and radial length is read worse than aligned length; use a `bar`. Instead: precise comparison: `bar` (horizontal, sorted) or `lollipop`. Evidence: low. Reads well up to one series and about 40 categories. Native in plotly, matplotlib, echarts. Approximate in vega-lite, chartjs.

## [Parallel coordinates](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/parallel-coordinates.md)

How do many entities compare across many quantitative dimensions, and which dimensions move together? Excels at: revealing correlation between adjacent axes (parallel lines mean positive correlation, crossing lines mean negative) and spotting outliers across many variables. The picture: eight laptops across five measures, one line per laptop and one highlighted.

![Parallel coordinates](images/parallel-coordinates.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/parallel-coordinates.py --out parallel-coordinates.png
```

The source is [examples/gallery/src/parallel-coordinates.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/parallel-coordinates.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Each axis j is rescaled on its own: `u_ij = (x_ij - min_j) / (max_j - min_j)`. Item i is the polyline through `(j, u_ij)`, so lines that cross between two axes mean the two measures move in opposite directions.

**Notes.** Family: magnitude. Not for: a static chart for a general audience: the tangle of lines has no obvious reading; pick the finding and draw it as a `scatter` or `bar`. Instead: pairwise correlations: `splom` or `correlogram`. Evidence: medium. Reads well up to about 12 categories. Native in plotly, matplotlib, echarts. Approximate in vega-lite, observable-plot.

## [Pictogram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/pictogram.md)

How many units are there, shown as repeated icons a general audience can count? Excels at: making a number concrete and countable; the "one icon equals N" rule stated once. The picture: households with each kind of pet out of every 100, one circle for every five households.

![Pictogram](images/pictogram.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/pictogram.py --out pictogram.png
```

The source is [examples/gallery/src/pictogram.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/pictogram.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** With a unit of `u`, a value `v` is shown as `v / u` icons (here `u = 5`), with a part icon for the remainder. The reader counts icons: `value = icons * u`.

**Notes.** Family: magnitude. Not for: non-integer or large-range values: partial icons (FT: "do not slice off an arm") and thousands of icons both fail; use a `bar`. Instead: part of a whole as a 10 by 10 grid: `waffle`. Evidence: medium. Reads well up to one series and about 6 categories. Native in matplotlib, echarts. Approximate in vega-lite, plotly, observable-plot.

## [Word cloud](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/word-cloud.md)

Which words or terms appear most often in a body of text? Excels at: engagement and recall (Bateman et al. 2010 on embellishment), not at conveying quantities. The picture: the 30 most common words in a set of cafe reviews, larger for more mentions.

![Word cloud](images/word-cloud.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/word-cloud.py --out word-cloud.png
```

The source is [examples/gallery/src/word-cloud.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/word-cloud.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Font size follows the square root of the count, `size_i = s_min + (s_max - s_min) * sqrt(c_i / c_max)`, so that a word's area roughly follows its count. Each word is then placed at the first free spot along a spiral; position and colour mean nothing.

**Notes.** Family: magnitude. Not for: any question about how much more often one term appears than another: font size is a poor encoding, long words look bigger, and placement is random; a `bar` of the top 15 to 20 terms is the honest chart (Data to Viz caveat; selection rules item 4 list word clouds among charts to redesign). Instead: the default: `bar` (horizontal) of the top terms, sorted, with counts. Evidence: low. Reads well up to about 100 categories. Native in matplotlib. Approximate in vega-lite, chartjs, echarts.
