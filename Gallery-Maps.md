Maps: values that belong to places. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Choropleth map](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/choropleth.md)

How does a rate or ratio vary across regions? Excels at: locating a pattern the reader can tie to places they know; nothing else does that as directly (FT Visual Vocabulary). The picture: the share of homes with solar panels in the nine districts of an invented island.

![Choropleth map](images/choropleth.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/choropleth.py --out choropleth.png
```

The source is [examples/gallery/src/choropleth.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/choropleth.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Each region is filled with `c(rate_r)`, where the rate is a ratio such as `count_r / population_r`, on a sequential colour ramp. Mapping raw counts instead would mostly show where people live.

**Notes.** Family: spatial. Not for: totals or counts (population, sales, votes cast): large sparse regions win by area, the "land does not vote" problem (FT: "should always be rates rather than totals"). Use `bubble-map` for counts. Instead: counts and totals: `bubble-map` (proportional symbol). Evidence: medium. Reads well up to one series and about 7 categories. Native in vega-lite, plotly, matplotlib, echarts, observable-plot.

## [Bubble map](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/bubble-map.md)

How much of something is at each place? Excels at: showing where the mass is; the largest bubbles are found instantly (Franconeri et al. 2021 on fast extraction of extremes). The picture: the population of nine towns on the same invented island, one circle per town.

![Bubble map](images/bubble-map.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/bubble-map.py --out bubble-map.png
```

The source is [examples/gallery/src/bubble-map.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/bubble-map.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A circle at each place `(x_r, y_r)` with its area proportional to the count: `r = sqrt(k * v / pi)`. Counts go on circles and rates go on a choropleth.

**Notes.** Family: spatial. Not for: rates and ratios: a small region with a high rate gets a tiny bubble; use `choropleth`. Instead: rates: `choropleth`. Evidence: medium. Reads well up to about 3 series. Native in vega-lite, plotly, matplotlib, echarts, observable-plot.

## [Dot density map](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/dot-density-map.md)

How is a population or set of events spread across space? Excels at: showing concentration and emptiness at once; the eye reads density as a global statistic quickly (Franconeri et al. 2021). The picture: one dot for every 250 residents of the island, scattered inside each district.

![Dot density map](images/dot-density-map.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/dot-density-map.py --out dot-density-map.png
```

The source is [examples/gallery/src/dot-density-map.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/dot-density-map.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Region r gets `round(v_r / u)` dots at random positions inside its boundary, where one dot stands for `u` units (here `u = 250` residents). Density of ink then follows density of people; a single dot's position means nothing.

**Notes.** Family: spatial. Not for: reading a value for a region: dots cannot be counted; use `choropleth` for rates or `bubble-map` for totals. Instead: rates by region: `choropleth`. Evidence: low. Reads well up to about 4 series. Native in echarts, observable-plot. Approximate in vega-lite, plotly, matplotlib.

## [Flow map](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/flow-map.md)

How much moves from which place to which place? Excels at: tying a flow to real distance and direction; nothing else shows "most of it goes south along the coast". The picture: daily commuters into the island's main town from the other eight, thicker lines for more people.

![Flow map](images/flow-map.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/flow-map.py --out flow-map.png
```

The source is [examples/gallery/src/flow-map.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/flow-map.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A line from each origin `(x_o, y_o)` to the destination `(x_d, y_d)` with width `w = k * v_od`. Width is the only quantitative channel; the curve of a line is only there to keep lines apart.

**Notes.** Family: spatial. Not for: many-to-many flows among more than about 20 places: the hairball hides everything; aggregate, filter to the top flows, or use a `sankey`, `chord` or `adjacency-matrix`. Instead: many-to-many with no geography: `sankey` (directional stages) or `chord` (symmetric pairs). Evidence: low. Reads well up to one series. Native in echarts. Approximate in vega-lite, plotly, matplotlib.

## [Cartogram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/cartogram.md)

How big is each region when area stands for a value instead of land? Excels at: making area mean something; a Dorling cartogram is a `bubble-map` with overlaps resolved. The picture: the island's districts twice: by land area on the left, and as circles sized by residents on the right.

![Cartogram](images/cartogram.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/cartogram.py --out cartogram.png
```

The source is [examples/gallery/src/cartogram.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/cartogram.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A Dorling cartogram: region r becomes a circle of radius `sqrt(k * v_r / pi)`, started at the region's centre and then moved by the smallest amount that leaves no two circles overlapping, `dist(a, b) >= r_a + r_b`. Area now carries the weight, and colour can carry a rate.

**Notes.** Family: spatial. Not for: audiences unfamiliar with the geography or with cartograms: the distorted shapes look like errors; use a `tile-grid-map` or `hex-map`, which give equal weight without the shock. Instead: equal weight per region, no computation: `tile-grid-map` or `hex-map`. Evidence: low. Reads well up to one series and about 7 categories. Approximate in vega-lite, plotly, matplotlib, echarts.

## [Hex map](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/hex-map.md)

What is the value in each region or cell, on a hexagonal grid that keeps neighbours together? Excels at: equal visual weight per unit with a tidier, more map-like look than a `tile-grid-map`. The picture: 6,000 bike hires on the island counted in hexagons of equal area.

![Hex map](images/hex-map.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/hex-map.py --out hex-map.png
```

The source is [examples/gallery/src/hex-map.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/hex-map.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** The plane is tiled with regular hexagons of side `a` and area `(3 * sqrt(3) / 2) * a^2`, each point is assigned to the hexagon whose centre is nearest, and the hexagon is filled with `c(n_hex)`. Equal areas make the counts comparable as densities.

**Notes.** Family: spatial. Not for: readers unfamiliar with the geography or with hex cartograms: the shape distortion confuses; use `choropleth` or a `bar`. Instead: square tiles with labels and simpler code: `tile-grid-map`. Evidence: low. Reads well up to one series and about 7 categories. Native in vega-lite. Approximate in plotly, matplotlib, echarts, observable-plot.

## [Tile grid map](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/tile-grid-map.md)

What is the value in each region, giving every region the same visual weight? Excels at: equal weight per region and space for a label and value inside every tile (FT: "good for representing voting regions"). The picture: the 50 US states and DC as equal squares, coloured by Census Bureau region.

![Tile grid map](images/tile-grid-map.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/tile-grid-map.py --out tile-grid-map.png
```

The source is [examples/gallery/src/tile-grid-map.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/tile-grid-map.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Every region gets one tile of the same size at a hand-assigned cell `(col_r, row_r)` that keeps neighbours roughly in place, and the tile is filled with `c(v_r)`. Area carries nothing, so small regions count as much as large ones.

**Notes.** Family: spatial. Not for: readers who do not know the geography: without shapes the map is a coloured grid; a sorted `bar` says more. Instead: true shapes, rates: `choropleth`. Evidence: medium. Reads well up to one series and about 7 categories. Native in observable-plot. Approximate in vega-lite, plotly, chartjs, matplotlib, echarts.
