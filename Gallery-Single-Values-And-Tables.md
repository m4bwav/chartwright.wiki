Single values and tables: one number that matters, or exact numbers to look up. One part of the [Gallery](Gallery); the others are in the sidebar. Each command runs from the root of a clone of the repository with `vl-convert-python` or `matplotlib` installed ([Install Python](Install-Python#optional-the-renderer-packages)). All the data is invented.

## [Stat tile](https://github.com/m4bwav/chartwright/blob/master/kb/charts/stat-tile.md)

What is the current value, and how has it changed? Excels at: speed; a reader takes in a big number and its direction faster than any chart. The picture: three headline numbers, each with its change on last month and a twelve-month sparkline.

![Stat tile](images/stat-tile.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/stat-tile.py --out stat-tile.png
```

The source is [examples/gallery/src/stat-tile.py](https://github.com/m4bwav/chartwright/blob/master/examples/gallery/src/stat-tile.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** One number `v_now` set large, with its change on the comparison period: `delta = (v_now - v_prev) / v_prev`. The colour of the change follows whether a rise is good for that measure, not its sign.

**Notes.** Family: single-value. Not for: several comparable values (revenue by region): a row of tiles hides the comparison; use a `bar`. Instead: progress to a target: `bullet`. Evidence: medium. Reads well up to one series. Native in vega-lite, plotly, matplotlib, gsheets. Approximate in mermaid, terminal, echarts, pptx, quickchart.

## [Gauge](https://github.com/m4bwav/chartwright/blob/master/kb/charts/gauge.md)

Where does one value sit within a fixed range, shown as a dial? The picture: one value, a disk that is 72% full, as a needle on a half circle with three coloured ranges.

![Gauge](images/gauge.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/gauge.py --out gauge.png
```

The source is [examples/gallery/src/gauge.py](https://github.com/m4bwav/chartwright/blob/master/examples/gallery/src/gauge.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** The needle sits at the angle `theta = theta_min + (v - v_min) / (v_max - v_min) * (theta_max - theta_min)`. It shows one number against fixed thresholds, which a bullet chart does in a fraction of the space.

**Notes.** Family: single-value. Not for: any report or analysis: the angle encoding is imprecise, the dial wastes space, and readers cannot compare several gauges (guides from the FT to Datawrapper and Few discourage it; the 2026-09-17 taxonomy research lists it as declining). Instead: actual against target with bands: `bullet` (the default replacement). Evidence: low. Reads well up to one series. Native in plotly, echarts. Approximate in vega-lite, chartjs, matplotlib, quickchart.

## [Table](https://github.com/m4bwav/chartwright/blob/master/kb/charts/table.md)

What are the exact values, across several measures per row, and where are the patterns? Excels at: precision, many measures, and accessibility (the most screen-reader-friendly format). The picture: six products with exact revenue, sorted, with an inline bar and a signed change column.

![Table](images/table.png)

```sh
python scripts/cw.py render --target matplotlib --in examples/gallery/src/table.py --out table.png
```

The source is [examples/gallery/src/table.py](https://github.com/m4bwav/chartwright/blob/master/examples/gallery/src/table.py), written by hand: `cw.py build` has no Vega-Lite recipe for this chart.

**Formula.** No encoding beyond the numbers: rows sorted by the key column, numbers right-aligned so digits line up by place value. The inline bar has length `k * v_i / v_max`.

**Notes.** Family: table. Not for: the message is a trend, a distribution, or a relationship: readers cannot see shape in a column of numbers; draw the `line`, `histogram`, or `scatter` and offer the table as the alternative. Instead: one measure, ranking: `bar` or `lollipop`. Evidence: high. Reads well up to about 50 categories. Native in mermaid, plotly, matplotlib, terminal, xlsx, docx. Approximate in vega-lite, pptx, d2. Note 2026-12-22: builder, lint and layout rules added after Few 2012 ch. 8. `docx` and `xlsx` said `image`, against this page's own rule; both recipes were printed from LibreOffice (80 rows, header on every page), not opened in Word or Excel.
