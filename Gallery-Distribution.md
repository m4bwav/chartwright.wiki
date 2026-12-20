Distribution: how values are spread, where they cluster, and how sure an estimate is. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Histogram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/histogram.md)

What is the shape of one numeric variable: where is it centred, how spread out is it, is it skewed or bimodal? Excels at: the default distribution chart every reader understands; counts are lengths on a common baseline, the encoding read most accurately (Cleveland and McGill 1984). The picture: 120 checkout waiting times sorted into bins of equal width.

![Histogram](images/histogram.png)

```sh
python scripts/cw.py build --chart histogram --target vega-lite --data examples/gallery/data/waits.csv --x checkout --y minutes --title "Most checkout waits are between four and ten minutes" --source "invented sample data" --out histogram.vl.json
python scripts/cw.py render --target vega-lite --in histogram.vl.json --out histogram.png --scale 1.2
```

**Formula.** With bin width `h`, bin k covers `[b_k, b_k + h)` and its bar height is the count `n_k`. As a density the height is `n_k / (N * h)`, so the bar areas add up to 1.

**Notes.** Family: distribution. Not for: categorical data: that is a bar chart; a histogram's bars touch because the axis is continuous. Instead: smooth shape with large n: `density`. Evidence: high. Reads well up to about 3 series. Native in vega-lite, plotly, matplotlib, gsheets, observable-plot. Approximate in chartjs, echarts, quickchart.

## [Density plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/density.md)

What is the smooth shape of one numeric variable, and how do two or three groups' shapes compare? Excels at: a clean shape comparison for a few groups on one axis. The picture: waiting times at three kinds of checkout as three smooth overlapping curves.

![Density plot](images/density.png)

```sh
python scripts/cw.py render --target vega-lite --in examples/gallery/src/density.vl.json --out density.png --scale 1.2
```

The source is [examples/gallery/src/density.vl.json](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/density.vl.json), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A kernel density estimate: `f(x) = (1 / (n * h)) * sum_i K((x - x_i) / h)`, with a Gaussian kernel `K` and bandwidth `h`. The area under each curve is 1, and a larger `h` gives a smoother curve.

**Notes.** Family: distribution. Not for: small n (under about 50): smoothing invents shape; a `strip` or `histogram` is honest. Instead: counts, small n, or bounded data: `histogram`. Evidence: medium. Reads well up to about 3 series. Native in vega-lite, matplotlib. Approximate in plotly, chartjs, echarts, observable-plot. Note 2026-12-20: Vega-Lite recipe gained stack null on y while building the gallery; coloured areas stacked without it.

## [Box plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/boxplot.md)

How do the median and spread of a numeric variable compare across groups? Excels at: compact, honest comparison of central value and spread across many groups on one axis. The picture: the same waiting times as one box per kind of checkout.

![Box plot](images/boxplot.png)

```sh
python scripts/cw.py build --chart boxplot --target vega-lite --data examples/gallery/data/waits.csv --x checkout --y minutes --title "Staffed tills have the longest and most varied waits" --source "invented sample data" --out boxplot.vl.json
python scripts/cw.py render --target vega-lite --in boxplot.vl.json --out boxplot.png --scale 1.2
```

**Formula.** The box runs from the first quartile `Q1` to the third `Q3` with a line at the median. `IQR = Q3 - Q1`, the whiskers reach the furthest points inside `[Q1 - 1.5 * IQR, Q3 + 1.5 * IQR]`, and points beyond are drawn alone.

**Notes.** Family: distribution. Not for: hiding bimodality: two clusters produce the same box as one wide hump (Matejka and Fitzmaurice 2017); check with a `histogram` or `violin` first. Instead: shape matters (bimodal, skewed): `violin`; shape plus raw values plus summary: `raincloud`. Evidence: medium. Reads well up to about 20 categories. Native in vega-lite, plotly, matplotlib, echarts, observable-plot. Approximate in chartjs, quickchart.

## [Violin plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/violin.md)

What is the full shape of a numeric variable in each group, not just its median and spread? Excels at: showing that two groups with the same median have different shapes (FT: "more complex distributions"). The picture: exam scores in three classes, with the width of each shape showing where scores cluster.

![Violin plot](images/violin.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/violin.py --out violin.png
```

The source is [examples/gallery/src/violin.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/violin.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** The half-width at value y is `w(y) = k * f(y)`, where `f` is the kernel density estimate `(1 / (n * h)) * sum_i K((y - y_i) / h)`, mirrored about the centre line. The thick bar inside runs from `Q1` to `Q3` and the line marks the median.

**Notes.** Family: distribution. Not for: small n: the smooth outline invents shape from a handful of points; use `strip` or `beeswarm`. Instead: summary only, many groups: `boxplot`. Evidence: medium. Reads well up to about 12 categories. Native in plotly, matplotlib. Approximate in vega-lite, chartjs, echarts, quickchart, observable-plot.

## [Strip plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/strip.md)

What are all the values in each category, in the least space? Excels at: compactness; thirty categories fit in the height a box plot needs for ten. The picture: every one of the 120 waiting times as a tick, one column per kind of checkout.

![Strip plot](images/strip.png)

```sh
python scripts/cw.py build --chart strip --target vega-lite --data examples/gallery/data/waits.csv --x checkout --y minutes --title "Every wait, one tick each" --source "invented sample data" --out strip.vl.json
python scripts/cw.py render --target vega-lite --in strip.vl.json --out strip.png --scale 1.2
```

**Formula.** One mark per observation at its own value `y_j`, in the column of its group. Nothing is summarised: `n` rows give `n` marks.

**Notes.** Family: distribution. Not for: many values share the same reading: the ticks stack and hide each other (FT's caveat). Add jitter or transparency, or switch to `beeswarm`. Instead: overlap-free small n: `beeswarm`. Evidence: medium. Reads well up to about 30 categories. Native in vega-lite, plotly, matplotlib, observable-plot. Approximate in chartjs, echarts.

## [Beeswarm plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/beeswarm.md)

Where does every individual sit along one measure, and which ones stand out? Excels at: an honest small-n distribution with no invented shape; density is visible as the swarm's width, and no point hides another. The picture: 150 runners' finish times in three age groups, every runner one dot.

![Beeswarm plot](images/beeswarm.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/beeswarm.py --out beeswarm.png
```

The source is [examples/gallery/src/beeswarm.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/beeswarm.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Each point keeps its exact value on the value axis. On the other axis it takes the smallest offset `dx` for which it touches no earlier point: `(dx - dx_j)^2 + (y - y_j)^2 >= d^2` for every placed point j, where `d` is the dot's diameter.

**Notes.** Family: distribution. Not for: large n (above a few hundred): the swarm grows wider than the axis allows and the layout collapses into a blob; use `violin`, `histogram` or `hexbin`. Instead: larger n or exact positions: `strip` with jitter or transparency. Evidence: medium. Reads well up to about 8 categories. Native in matplotlib, echarts, observable-plot. Approximate in vega-lite, plotly.

## [Raincloud plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/raincloud.md)

What is the shape, the summary and every raw value of a numeric variable in each group, all at once? Excels at: one panel that answers "shape?", "median and spread?" and "any odd points?" without three charts. The picture: reaction times under three conditions, each shown three ways at once.

![Raincloud plot](images/raincloud.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/raincloud.py --out raincloud.png
```

The source is [examples/gallery/src/raincloud.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/raincloud.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Three layers of the same sample: a half violin `w(y) = k * f(y)` from the kernel density estimate, a box from `Q1` to `Q3` with the median, and the raw points jittered by a random offset on the category axis.

**Notes.** Family: distribution. Not for: large n (thousands): the rain saturates into a bar; thin the points, sample, or drop to `violin` with a box. Instead: many groups, summary only: `boxplot`. Evidence: medium. Reads well up to about 8 categories. Approximate in vega-lite, plotly, matplotlib, echarts, observable-plot.

## [Ridgeline plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/ridgeline.md)

How does the shape of a distribution shift across many ordered groups, such as months, years or dose levels? Excels at: a wall of distributions read as one landscape; the eye follows the peak from ridge to ridge. The picture: the spread of daily high temperatures for each month, twelve overlapping ridges.

![Ridgeline plot](images/ridgeline.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/ridgeline.py --out ridgeline.png
```

The source is [examples/gallery/src/ridgeline.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/ridgeline.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Row g is drawn on the baseline `b_g = g * step`, and its ridge is `b_g + s * f_g(x)`, where `f_g` is that group's kernel density estimate and `s` is large enough for neighbouring ridges to overlap. Heights are comparable within a ridge, not across the page.

**Notes.** Family: distribution. Not for: unordered groups: the stacking order is arbitrary and the "drift" it shows is fiction; use `boxplot` or `violin`. Instead: few groups: `density` overlaid, or `violin`. Evidence: low. Reads well up to about 30 categories. Approximate in vega-lite, plotly, matplotlib, echarts, observable-plot.

## [Cumulative distribution (ECDF)](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/ecdf.md)

What fraction of values is below x, and how do several distributions compare across their whole range? Excels at: distribution comparison without a single analyst choice that could change the picture. The picture: the share of waits at or below each number of minutes, one stepped line per kind of checkout.

![Cumulative distribution (ECDF)](images/ecdf.png)

```sh
python scripts/cw.py render --target vega-lite --in examples/gallery/src/ecdf.vl.json --out ecdf.png --scale 1.2
```

The source is [examples/gallery/src/ecdf.vl.json](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/ecdf.vl.json), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** The empirical cumulative distribution: `F(x) = (number of x_i <= x) / n`, a step of `1 / n` at every observation. The median is where `F(x) = 0.5`, and no bin width or bandwidth has to be chosen.

**Notes.** Family: distribution. Not for: general audiences without a caption: the cumulative axis is unfamiliar and readers look for a peak that is not there. Instead: shape of one variable: `histogram`, `density`. Evidence: medium. Reads well up to about 6 series. Native in plotly, matplotlib. Approximate in vega-lite, chartjs, echarts, observable-plot.

## [Q-Q plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/qq.md)

Does a sample follow a theoretical distribution (usually normal), or the same distribution as another sample? Excels at: a sharp visual test of distributional fit where a histogram is too coarse to judge the tails. The picture: 200 delivery times against the quantiles of a normal distribution, with the line a normal sample would follow.

![Q-Q plot](images/qq.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/qq.py --out qq.png
```

The source is [examples/gallery/src/qq.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/qq.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Sort the sample and plot the i-th smallest value `x_(i)` against the theoretical quantile `q_i = Finv((i - 0.5) / n)`, where `Finv` is the inverse of the reference distribution's CDF. Points on a straight line mean the sample follows that distribution up to location and scale.

**Notes.** Family: distribution. Not for: any general audience: the axes are quantiles of quantiles and nothing else reads naturally; use a `histogram` with the fitted curve overlaid. Instead: shape for a non-statistical reader: `histogram` with a fitted normal curve, `density`. Evidence: low. Reads well up to about 3 series. Native in matplotlib. Approximate in vega-lite, plotly, chartjs, echarts, observable-plot.

## [Error bars](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/error-bars.md)

What is the estimate for each group and how uncertain is it? Excels at: a compact, honest statement of "this much, give or take this much" for many groups on one aligned scale. The picture: mean satisfaction with six council services, each with its 95% confidence interval.

![Error bars](images/error-bars.png)

```sh
python scripts/cw.py render --target vega-lite --in examples/gallery/src/error-bars.vl.json --out error-bars.png --scale 1.2
```

The source is [examples/gallery/src/error-bars.vl.json](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/error-bars.vl.json), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Each mean `m` is a dot with a bar from `m - z * s / sqrt(n)` to `m + z * s / sqrt(n)`, with `z = 1.96` for a 95% confidence interval. The same bar can mean one standard deviation or one standard error instead, so the axis title must say which.

**Notes.** Family: distribution. Not for: bar plus error bar (the "dynamite plot"): readers judge values inside the bar as more likely than values just outside it, though both are inside the interval (Correll and Gleicher 2014); draw a dot, not a bar. Instead: uncertainty over continuous x: `range-band` (fan or ribbon). Evidence: medium. Reads well up to about 3 series and about 20 categories. Native in vega-lite, plotly, matplotlib, observable-plot. Approximate in chartjs, echarts, pptx. Note 2026-12-20: Vega-Lite recipe now sorts by the mean field while building the gallery; sort -x gave alphabetical order across the two layers.

## [Population pyramid](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/population-pyramid.md)

How is a population distributed across age bands, and how do two groups (usually sexes) mirror each other? Excels at: the overall shape (expanding, stationary, contracting population) reads instantly, and bands line up across the centre for pairwise comparison. The picture: a town's residents by ten-year age band, women to the left and men to the right.

![Population pyramid](images/population-pyramid.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/population-pyramid.py --out population-pyramid.png
```

The source is [examples/gallery/src/population-pyramid.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/population-pyramid.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** For age band a, the left bar has length `F_a / N` and the right bar `M_a / N`, both measured from the centre line, where `N` is the whole population. The sex ratio of a band is `M_a / F_a`.

**Notes.** Family: distribution. Not for: more than two groups: mirrored bars only hold two; use `grouped-bar` or `small-multiples`. Instead: difference between the two sides: `diverging-bar` of male minus female per band. Evidence: medium. Reads well up to about 2 series and about 25 categories. Approximate in vega-lite, plotly, chartjs, matplotlib, echarts, observable-plot.
