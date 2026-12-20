Hierarchy: things inside things, with or without sizes. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Treemap](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/treemap.md)

How does a whole break into nested parts by size, and which parts dominate? Excels at: "what dominates" at two levels in a single rectangle, with room for labels on the big tiles. The picture: a household's monthly spending, one rectangle per item, grouped and coloured by category.

![Treemap](images/treemap.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/treemap.py --out treemap.png
```

The source is [examples/gallery/src/treemap.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/treemap.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A node of value `v` inside a parent of value `V` and area `A` gets the area `A * v / V`, so every rectangle's area is proportional to its value all the way down. The picture uses slice-and-dice: each rectangle is cut along its longer side, largest part first.

**Notes.** Family: hierarchy. Not for: flat data with a handful of categories: a sorted `bar` reads the sizes far more accurately (Heer and Bostock 2010). Instead: few parts, one level: `bar` or `pie`; several wholes: `stacked-bar-100`. Evidence: medium. Reads well up to about 30 categories. Native in mermaid, plotly, echarts, gsheets. Approximate in vega-lite, chartjs, matplotlib, quickchart. Note 2026-10-17: Mermaid floor corrected from 12.0 to 11.8 (release notes; chartwright-curate R-20261017-1).

## [Sunburst chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/sunburst.md)

How does a whole split into nested levels, and what path leads to each leaf? Excels at: showing depth and containment in a compact circle; the inner ring gives the top-level shares, the outer rings the detail. The picture: the same household spending as two rings, categories inside and items outside.

![Sunburst chart](images/sunburst.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/sunburst.py --out sunburst.png
```

The source is [examples/gallery/src/sunburst.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/sunburst.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A node spans the angle `360 * v / V_root` degrees and sits in the ring for its depth, between radii `d * w` and `(d + 1) * w`; children share their parent's angular span. Angles are comparable across rings, areas are not.

**Notes.** Family: hierarchy. Not for: reading or comparing sizes at outer rings: arc lengths at different radii are not comparable, and thin outer arcs are unreadable. Use `icicle` or `treemap`. Instead: same data with readable labels: `icicle`; size dominance at scale: `treemap`. Evidence: low. Reads well up to about 20 categories. Native in plotly, echarts. Approximate in vega-lite, matplotlib.

## [Icicle chart](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/icicle.md)

How does a hierarchy partition by size at every level, with labels readable at each depth? Excels at: deep hierarchies with many small leaves, with zoom-on-click in interactive versions. The picture: a disk's folders as three rows of rectangles, each child directly under its parent.

![Icicle chart](images/icicle.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/icicle.py --out icicle.png
```

The source is [examples/gallery/src/icicle.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/icicle.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A node at depth d is a rectangle in row d whose width is `W * v / V_root`, with `v` the sum of its leaves; children are laid side by side under their parent. All rectangles share one length scale, which makes sizes easier to compare than in a sunburst.

**Notes.** Family: hierarchy. Not for: two levels with few parts: a `stacked-bar` or `treemap` is simpler. Instead: shares that dominate, fewer levels: `treemap`; radial, drill-down aesthetic: `sunburst`. Evidence: low. Reads well up to about 40 categories. Native in plotly. Approximate in vega-lite, matplotlib, echarts.

## [Circle packing](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/circle-packing.md)

How does a hierarchy nest, with each node sized by a value, in a picture readers find inviting? Excels at: making nesting obvious at a glance; circles inside circles read as "part of" without explanation. The picture: a company's teams as circles sized by headcount, packed inside their department's circle.

![Circle packing](images/circle-packing.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/circle-packing.py --out circle-packing.png
```

The source is [examples/gallery/src/circle-packing.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/circle-packing.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A leaf of value `v` is a circle of radius `r = sqrt(k * v / pi)`, placed so that no two leaves overlap. Each parent is a circle drawn around its children, so a parent's area is larger than the sum of its children's and only the leaves are to scale.

**Notes.** Family: hierarchy. Not for: comparing sizes: circular area is the weakest area encoding (Heer and Bostock 2010) and packing wastes up to a third of the space in gaps, so a `treemap` or `bar` is always more accurate. Instead: sizes and hierarchy, space-filling: `treemap`; depth with labels: `icicle`; radial: `sunburst`. Evidence: low. Reads well up to about 50 categories. Approximate in vega-lite, matplotlib.

## [Tree diagram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/tree.md)

What is the structure of a hierarchy, who reports to whom, what contains what? Excels at: showing levels, siblings and paths with labels on every node. The picture: a small company's reporting lines, from the CEO on the left to the teams on the right.

![Tree diagram](images/tree.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/tree.py --out tree.png
```

The source is [examples/gallery/src/tree.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/tree.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A node's x position is its depth. Leaves take consecutive rows, and a parent sits at the mean row of its children: `y_parent = mean(y_child)`. Only the links carry information; there is no quantity.

**Notes.** Family: hierarchy. Not for: nodes carry a size that matters: use `treemap`, `icicle` or `sunburst`. Instead: sizes: `treemap`, `icicle`, `sunburst`; aesthetics with rough sizes: `circle-packing`. Evidence: low. Reads well up to about 100 categories. Native in mermaid, echarts, observable-plot, d2, plantuml. Approximate in vega-lite, plotly, matplotlib, gsheets.

## [Dendrogram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/dendrogram.md)

How do items cluster together, and at what distance do the clusters merge? Excels at: turning a distance matrix into a readable picture of nested similarity, with the merge heights as an aligned scale. The picture: ten cheeses clustered by five taste scores, joined at the height where their groups merge.

![Dendrogram](images/dendrogram.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/dendrogram.py --out dendrogram.png
```

The source is [examples/gallery/src/dendrogram.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/dendrogram.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Agglomerative clustering: start with one cluster per item and keep merging the two closest clusters. With average linkage the distance between clusters A and B is `(1 / (|A| * |B|)) * sum_(a in A) sum_(b in B) dist(a, b)`, and each join is drawn at that height.

**Notes.** Family: hierarchy. Not for: structure without distances (an org chart): a `tree` is the plain form; the height axis would be meaningless. Instead: no heights: `tree`; sizes instead of distances: `treemap` or `icicle`. Evidence: low. Reads well up to about 100 categories. Native in observable-plot. Approximate in vega-lite, plotly, matplotlib, echarts, d2, plantuml.
