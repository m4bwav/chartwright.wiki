Correlation: how two or more measures move together. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Scatter plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/scatter.md)

Is there a relationship between two numeric variables, and where are the clusters and outliers? Excels at: the default for "X relates to Y"; both axes are position on a common scale, so each point's two values are read accurately, and the cloud's shape is grasped at once. The picture: 60 students by hours studied and test score.

![Scatter plot](images/scatter.png)

```sh
python scripts/cw.py build --chart scatter --target vega-lite --data examples/gallery/data/study.csv --x hours --y score --title "Scores rise with hours of study" --source "invented sample data" --out scatter.vl.json
python scripts/cw.py render --target vega-lite --in scatter.vl.json --out scatter.png --scale 1.2
```

**Formula.** One point per row at `(x_i, y_i)`. The strength of a straight-line relation is Pearson's `r = sum((x_i - mx) * (y_i - my)) / sqrt(sum((x_i - mx)^2) * sum((y_i - my)^2))`.

**Notes.** Family: correlation. Not for: implying causation: a scatter shows association; the title must not say "X drives Y" unless the design supports it. Instead: third numeric variable: `bubble` (size) or colour ramp. Evidence: high. Reads well up to about 4 series. Native in vega-lite, plotly, chartjs, matplotlib, echarts, pptx, quickchart, xlsx, gsheets, observable-plot, plantuml.

## [Bubble chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/bubble.md)

How do two numeric variables relate, with a third rough magnitude shown by size? Excels at: adding weight to a relationship so the reader does not treat a tiny unit and a huge one as equal points. The picture: ten towns by income and life expectancy, with circle area for population.

![Bubble chart](images/bubble.png)

```sh
python scripts/cw.py build --chart bubble --target vega-lite --data examples/gallery/data/towns.csv --x income --y life --series people --title "Richer towns live longer, whatever their size" --source "invented sample data" --out bubble.vl.json
python scripts/cw.py render --target vega-lite --in bubble.vl.json --out bubble.png --scale 1.2
```

**Formula.** A point at `(x_i, y_i)` whose area follows the third value: `A_i = k * z_i`, so the radius is `r_i = sqrt(k * z_i / pi)`. Scaling the radius by `z` would square the difference.

**Notes.** Family: correlation. Not for: reading size precisely: circular area is one of the worst-read encodings (Heer and Bostock 2010); if the third value matters, put it on an axis or in a `small-multiples` panel. Instead: third variable only roughly needed: colour ramp on a `scatter`. Evidence: medium. Reads well up to about 4 series. Native in vega-lite, plotly, chartjs, matplotlib, echarts, pptx, quickchart, xlsx, gsheets, observable-plot. Approximate in plantuml.

## [Heatmap](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/heatmap.md)

What is the pattern of a value across two categorical dimensions? Excels at: pattern over a large grid at a glance; nothing else shows 2,000 values on one screen. The picture: bike hires at six docking stations in five three-hour slots, darker for more.

![Heatmap](images/heatmap.png)

```sh
python scripts/cw.py build --chart heatmap --target vega-lite --data examples/gallery/data/rides.csv --x hours --y rides --series station --title "Central is busy all day; Station and Harbour peak at the commute" --source "invented sample data" --out heatmap.vl.json
python scripts/cw.py render --target vega-lite --in heatmap.vl.json --out heatmap.png --scale 1.2
```

**Formula.** Cell `(i, j)` takes the colour `c((v_ij - v_min) / (v_max - v_min))` from a single-hue ramp. Rows and columns are categories; the colour is the only quantitative channel.

**Notes.** Family: correlation. Not for: precise values: colour is the bottom of the Cleveland and McGill ranking; add numbers in the cells or use a `table` when values must be read. Instead: values must be read: `table` with heat colouring or inline bars. Evidence: medium. Reads well up to about 50 categories. Native in vega-lite, plotly, matplotlib, echarts, observable-plot. Approximate in chartjs.

## [Correlogram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/correlogram.md)

Which pairs among many variables are strongly correlated, positively or negatively? Excels at: pattern spotting across many pairs at once, and showing blocks of related variables when rows are ordered by clustering. The picture: Pearson correlations between four body measures of 60 invented seabirds.

![Correlogram](images/correlogram.png)

```sh
python scripts/cw.py render --target vega-lite --in examples/gallery/src/correlogram.vl.json --out correlogram.png --scale 1.2
```

The source is [examples/gallery/src/correlogram.vl.json](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/correlogram.vl.json), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Cell `(i, j)` shows `r_ij = cov(x_i, x_j) / (s_i * s_j)` on a diverging colour scale fixed at `[-1, 1]`, with white at 0. The matrix is symmetric, `r_ij = r_ji`, and the diagonal is 1.

**Notes.** Family: correlation. Not for: fewer than about five variables: a `splom` shows the actual relationships, including non-linear ones, which a correlation coefficient hides. Instead: few variables: `splom`. Evidence: medium. Reads well up to about 30 categories. Native in vega-lite, plotly, matplotlib, observable-plot. Approximate in chartjs, echarts.

## [Scatterplot matrix](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/splom.md)

Which pairs of several numeric variables are related, and what does each variable's distribution look like? Excels at: one screen that surveys every pairwise relationship, with each variable's distribution on the diagonal. The picture: three body measures of the same seabirds, every pair plotted against each other, coloured by colony.

![Scatterplot matrix](images/splom.png)

```sh
python scripts/cw.py render --target vega-lite --in examples/gallery/src/splom.vl.json --out splom.png --scale 1.2
```

The source is [examples/gallery/src/splom.vl.json](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/splom.vl.json), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** For p variables the panel in row i and column j is the scatter of `(x_j, x_i)`, giving `p * p` panels, or `p * (p - 1) / 2` distinct pairs. Panels in one row share a y axis and panels in one column share an x axis.

**Notes.** Family: correlation. Not for: more than about eight variables: 64 tiny panels with unreadable axes; use a `correlogram` to find the interesting pairs first. Instead: many variables, quick survey: `correlogram`. Evidence: medium. Reads well up to about 3 series. Native in vega-lite, plotly, matplotlib. Approximate in echarts, observable-plot.

## [Hexbin plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/hexbin.md)

Where is the mass in a scatter of many thousands of points, and does the relationship still hold under the pile? Excels at: turning a black blob into a readable density surface; hexagons avoid the row-and-column striping that square bins produce and pack more evenly. The picture: 20,000 taxi trips by distance and fare, counted in hexagons.

![Hexbin plot](images/hexbin.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/hexbin.py --out hexbin.png
```

The source is [examples/gallery/src/hexbin.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/hexbin.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Each point `(x, y)` is assigned to the nearest hexagon centre on a regular hexagonal grid, and each hexagon is coloured by its count `n_hex`. Dividing by the hexagon's area turns the count into a density.

**Notes.** Family: correlation. Not for: small n (under a few hundred): binning hides individual points that a `scatter` would show fine. Instead: overlaying groups or a smooth surface: `density-2d`. Evidence: medium. Reads well up to one series. Native in matplotlib, observable-plot. Approximate in vega-lite, plotly, echarts.

## [2D density plot](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/density-2d.md)

Where do two continuous variables concentrate together, and how many modes does the joint distribution have? Excels at: revealing multimodality and the shape of the relationship without overplotting. The picture: 600 eruptions by length and by the wait before them, as filled contours with the points underneath.

![2D density plot](images/density-2d.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/density-2d.py --out density-2d.png
```

The source is [examples/gallery/src/density-2d.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/density-2d.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A two-dimensional kernel density estimate: `f(x, y) = (1 / (n * hx * hy)) * sum_i K((x - x_i) / hx) * K((y - y_i) / hy)`. The contours join points of equal `f`, so each ring encloses a region of higher density.

**Notes.** Family: correlation. Not for: few points (under a few hundred): the smoothing invents structure; use `scatter`. Instead: many points, literal counts: `hexbin`. Evidence: medium. Reads well up to about 3 series. Native in plotly, matplotlib, observable-plot. Approximate in vega-lite, echarts.

## [Quadrant chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/quadrant.md)

Which items fall into which of four groups defined by two criteria, such as high impact and low effort? Excels at: turning two scores into a decision category the reader can act on. The picture: twelve feature ideas placed by effort and by value, with the low-effort, high-value corner shaded.

![Quadrant chart](images/quadrant.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/quadrant.py --out quadrant.png
```

The source is [examples/gallery/src/quadrant.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/quadrant.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A scatter of `(x_i, y_i)` cut by two reference lines `x = x_0` and `y = y_0`. The quadrant of a point is the pair of signs `(sign(x_i - x_0), sign(y_i - y_0))`; where the cuts sit is a judgement, so say how they were chosen.

**Notes.** Family: correlation. Not for: the scores are real measurements and the relationship matters: the quadrant lines impose false thresholds; use a `scatter` and let the reader see the distribution. Instead: measured data: `scatter` (add reference lines for thresholds). Evidence: low. Reads well up to one series and about 25 categories. Native in mermaid. Approximate in vega-lite, plotly, chartjs, matplotlib, echarts, observable-plot.
