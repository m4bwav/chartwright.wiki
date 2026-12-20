Flow and networks: what moves between places or stages, and what is connected to what. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented. Until the `chart-gallery` branch is merged, clone that branch: `git clone --branch chart-gallery https://github.com/m4bwav/chartwright`.

## [Sankey diagram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/sankey.md)

How do quantities flow from sources to destinations, and where do they end up? Excels at: showing allocation and loss along a path in one picture; node heights add up, so totals are visible without a second chart (FT Visual Vocabulary; Datawrapper 2025 lists Sankey under "flows"). The picture: where a household's energy comes from and what it is used for, with ribbon width for kWh.

![Sankey diagram](images/sankey.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/sankey.py --out sankey.png
```

The source is [examples/gallery/src/sankey.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/sankey.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** A link's width is proportional to its flow, `w_ab = k * f_ab`, and a node's height is `k * max(inflow, outflow)`. At a node where nothing is lost, `sum(inflow) = sum(outflow)`.

**Notes.** Family: flow. Not for: cycles or feedback loops: a Sankey is acyclic; use a `network` or `chord`. Instead: categorical variables across ordered stages (class to survival, party to vote): `alluvial`. Evidence: medium. Reads well up to about 20 categories. Native in mermaid, plotly, echarts. Approximate in chartjs, matplotlib, quickchart.

## [Alluvial diagram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/alluvial.md)

How do groups redistribute across the categories of several ordered variables? Excels at: showing where a group came from and went to at the same time (Datawrapper 2025 groups alluvial with Sankey under "flows"; `ggalluvial` made it common in research). The picture: how 1,000 voters moved between three parties over three elections.

![Alluvial diagram](images/alluvial.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/alluvial.py --out alluvial.png
```

The source is [examples/gallery/src/alluvial.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/alluvial.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** At each stage the cohort is partitioned into categories, and a block's height is its count `n_(stage, category)`. A ribbon between neighbouring stages has thickness `n(a -> b)`, and every stage adds up to the same total N.

**Notes.** Family: flow. Not for: quantities that are not the same units all the way through (energy to money): that is a `sankey` of conserved flow, and the node columns are not variables. Instead: conserved flows through processes: `sankey`. Evidence: medium. Reads well up to about 8 categories. Native in mermaid, plotly, echarts. Approximate in chartjs, matplotlib, quickchart.

## [Chord diagram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/chord.md)

How much flows between each pair in a small set of entities, in both directions, and who are the net winners? Excels at: showing all pairwise relations of a small set in one compact circle (FT Visual Vocabulary: "two-way flows and net winners"). The picture: yearly moves between five regions, with the three largest flows drawn strongly.

![Chord diagram](images/chord.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/chord.py --out chord.png
```

The source is [examples/gallery/src/chord.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/chord.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** From a flow matrix `m_ij` (row sends, column receives), region i gets an arc of length proportional to `sum_j (m_ij + m_ji)`. The ribbon for i to j covers `m_ij` of arc at i's end and the same `m_ij` inside j's arc.

**Notes.** Family: flow. Not for: general audiences or a quick read: most readers do not know that ribbon width at each end means outflow; use a `sankey` with the entities on both sides, or an `adjacency-matrix`. Instead: directional, staged flows: `sankey`; categorical cohorts: `alluvial`. Evidence: low. Reads well up to about 10 categories. Native in matplotlib, echarts. Approximate in plotly.

## [Arc diagram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/arc-diagram.md)

Which items in an ordered sequence are linked, and how far apart are the linked ones? Excels at: keeping node order legible while still showing links; a `network` layout loses the order. The picture: ten characters of a play on one line, with an arc for each pair that shares a scene.

![Arc diagram](images/arc-diagram.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/arc-diagram.py --out arc-diagram.png
```

The source is [examples/gallery/src/arc-diagram.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/arc-diagram.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Nodes sit on a line at positions `x_i`. A link between i and j is a half circle centred at `(x_i + x_j) / 2` with radius `|x_j - x_i| / 2`, and its line width follows the link's weight. The order of the nodes decides how readable it is.

**Notes.** Family: flow. Not for: dense graphs: arcs pile up and the picture is a rainbow; use `adjacency-matrix` (always readable) or `edge-bundling`. Instead: dense or large: `adjacency-matrix`. Evidence: low. Reads well up to about 40 categories. Approximate in vega-lite, plotly, matplotlib, echarts, observable-plot.

## [Network diagram](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/network.md)

Who is connected to whom, and what is the structure of the connections? Excels at: giving a gestalt of structure that no table conveys; the eye finds clusters and hubs as global features (Franconeri et al. 2021). The picture: 16 club members and who knows whom, laid out by a spring simulation.

![Network diagram](images/network.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/network.py --out network.png
```

The source is [examples/gallery/src/network.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/network.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Positions come from a force-directed layout (Fruchterman and Reingold 1991): every pair of nodes repels with force `k^2 / d` and every edge pulls with force `d^2 / k`, where `d` is the distance and `k` the ideal edge length. Distance on the page is therefore only a rough guide to closeness.

**Notes.** Family: relationship. Not for: dense graphs (edge density above roughly 0.1) or more than a few hundred nodes: the hairball; use `adjacency-matrix`, filter to a subgraph, or aggregate nodes. Instead: dense or large: `adjacency-matrix`. Evidence: medium. Reads well up to about 200 categories. Native in matplotlib, echarts, d2. Approximate in mermaid, vega-lite, plotly, plantuml.

## [Adjacency matrix](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/adjacency-matrix.md)

Which pairs are connected and how strongly, for every pair at once? Excels at: completeness and lookup; every pair has a place, and a reader can find A to B in two moves (Ghoniem, Fekete and Castagliola 2004). The picture: messages sent between eight people in two teams, senders in rows and receivers in columns.

![Adjacency matrix](images/adjacency-matrix.png)

```sh
python scripts/cw.py render --target vega-lite --in examples/gallery/src/adjacency-matrix.vl.json --out adjacency-matrix.png --scale 1.2
```

The source is [examples/gallery/src/adjacency-matrix.vl.json](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/adjacency-matrix.vl.json), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Cell `(i, j)` is coloured by the weight `w_ij` of the link from i to j, and left empty when there is none. An undirected network gives a symmetric matrix; ordering rows and columns by cluster brings groups out as blocks on the diagonal.

**Notes.** Family: relationship. Not for: path following (A to B to C): readers must hop between cells; a `network` diagram wins for small sparse graphs. Instead: small sparse graph, structure and paths: `network`. Evidence: medium. Reads well up to about 60 categories. Native in vega-lite, plotly, matplotlib, observable-plot. Approximate in chartjs, echarts.

## [Hierarchical edge bundling](https://github.com/m4bwav/chartwright/blob/chart-gallery/kb/charts/edge-bundling.md)

Which parts of a hierarchy are linked to which other parts, and where do the links concentrate? Excels at: turning many links into a few thick bundles that read as group-to-group relations. The picture: imports between 24 source files in four packages, with the links pulled toward the packages they pass through.

![Hierarchical edge bundling](images/edge-bundling.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/edge-bundling.py --out edge-bundling.png
```

The source is [examples/gallery/src/edge-bundling.py](https://github.com/m4bwav/chartwright/blob/chart-gallery/examples/gallery/src/edge-bundling.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** Leaves sit on a circle, and a link from a to b is a smooth curve whose control points are the path from a up the hierarchy to the common ancestor and down to b. Each control point is relaxed by the bundling strength `beta`: `P'_i = beta * P_i + (1 - beta) * (P_0 + (i / (n - 1)) * (P_(n-1) - P_0))` (Holten 2006).

**Notes.** Family: relationship. Not for: no meaningful hierarchy: the bundling routes along an arbitrary tree and the bundles lie; use `network` or `adjacency-matrix`. Instead: grouped links with exact values: `adjacency-matrix` with rows and columns sorted by the hierarchy. Evidence: medium. Reads well up to about 300 categories. Approximate in echarts.
