Each recipe ran as shown from a fresh clone on 2026-12-20, on Linux with Python 3.13.18: version 1.7.1, from the branch that was merged the same day. The renderers were vl-convert 1.9.0, matplotlib 3.11.2, python-pptx 1.0.2, openpyxl 3.1.5 and python-docx 1.2.0. For a recipe per chart type, with its picture, see the [Gallery](Gallery). The data files are the ones on [Home](Home#the-smallest-example) and [How charts are picked and built](How-Charts-Are-Picked-And-Built): `regions.csv` (sales for North, South and East) and `sales.csv` (the same regions split into products A and B). With the skill installed, you would ask the agent for each of these in a sentence, and it would run the same commands.

## A chart in a Markdown report

A Mermaid block appended to a report renders in place on GitHub, GitLab and Obsidian. Given this `report.md`.

```markdown
# Quarterly report

Sales rose in the South.
```

````console
$ python scripts/cw.py build --chart bar --target mermaid --data regions.csv --x region --y sales --title "South leads on sales" >> report.md
$ cat report.md
# Quarterly report

Sales rose in the South.
```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2a7ddf,#d55e00,#009e73,#cc79a7,#f31659"}}}}%%
xychart-beta
    title "South leads on sales"
    x-axis ["North", "South", "East"]
    y-axis "sales" 0 --> 250
    bar [200, 225, 130]
```
````

A note about combined rows would go to standard error, so it stays out of the file. The skill puts the block right after the claim it supports, not at the end.

## An editable PowerPoint chart

The `pptx` target writes a python-pptx script, and `render` runs it. The chart in the deck is a real PowerPoint chart, with its data, not a picture:

```console
$ python scripts/cw.py build --chart column --target pptx --data sales.csv --x region --y sales --series product --out chart.py --png deck.pptx
wrote chart.py (1011 chars)
$ python scripts/cw.py render --target pptx --in chart.py --out deck.pptx
wrote deck.pptx (34739 bytes)
```

The size changes by a few bytes from run to run, because the file is a zip with timestamps. The deck was not opened in PowerPoint.

## A Word document with the chart and a caption

Word charts cannot be written with python-docx, so the `docx` target renders the Vega-Lite chart to a PNG and writes a document with a heading, the picture six inches wide, and a caption. It needs `vl-convert-python` and `python-docx`:

```console
$ python scripts/cw.py build --chart bar --target docx --data regions.csv --x region --y sales --title "South leads on sales" --out chart.py --png report.docx
wrote chart.py (1001 chars)
$ python scripts/cw.py render --target docx --in chart.py --out report.docx
wrote report.docx (53754 bytes)
```

For a longer document, render the PNG yourself (next recipe) and place it with your own tools.

## A PNG for slides, Slack or email

These hosts reject or spoil SVG, so render a PNG at twice the size. The dumbbell shows two values per category, here from `cities.csv` with `before` and `after` columns (Austin 10 to 14, Dallas 12 to 11, Houston 9 to 15):

```console
$ python scripts/cw.py build --chart dumbbell --target vega-lite --data cities.csv --x city --y before --y2 after --out dumbbell.vl.json
wrote dumbbell.vl.json (1059 chars)
$ python scripts/cw.py render --target vega-lite --in dumbbell.vl.json --out dumbbell.png
wrote dumbbell.png (185247 bytes)
```

Keep `dumbbell.vl.json` beside the PNG, so the chart can be rebuilt when the numbers change.

## An Excel chart with its data

```console
$ python scripts/cw.py build --chart grouped-bar --target xlsx --data sales.csv --x region --y sales --series product --out chart.py --png book.xlsx
wrote chart.py (1097 chars)
$ python scripts/cw.py render --target xlsx --in chart.py --out book.xlsx
wrote book.xlsx (6665 bytes)
```

As with PowerPoint, the size varies by a byte or two, and the workbook was not opened in Excel.

## A funnel on a web page

Mermaid has no funnel, and ECharts does. `--html` writes a page that loads ECharts from cdn.jsdelivr.net. Given `funnel.csv` with the stages Visited 12000, Signed up 3100, Activated 1450 and Paid 380:

```console
$ python scripts/cw.py build --chart funnel --target echarts --data funnel.csv --x stage --y users --html --out funnel.html
wrote funnel.html (966 chars)
```

The page was written, not opened in a browser.

## A line with its source, its latest value and a forecast

A chart gets shared without the page around it, so `--source` puts the source under the title, inside the image. `--highlight-latest` marks and labels only the newest point, and `--forecast-from` dashes the line from the first forecast value on, with a key. With `prices.csv` from [Home](Home#the-smallest-example):

```console
$ python scripts/cw.py build --chart line --target vega-lite --data prices.csv --x date --y price --title "Prices rose 12% in the first half" --source "Shop ledger, 2026" --highlight-latest --out line.vl.json
wrote line.vl.json (2048 chars)
$ python scripts/cw.py lint line.vl.json
lint: no findings
$ python scripts/cw.py build --chart line --target vega-lite --data prices.csv --x date --y price --title "Prices are forecast to ease after April" --source "Shop ledger, 2026" --forecast-from 2026-05-01 --out forecast.vl.json
wrote forecast.vl.json (1367 chars)
$ python scripts/cw.py lint forecast.vl.json
lint: no findings
```

`lint` finds nothing to report in either. Render them as in the PNG recipe above.

## A log axis and an unfinished last year

Values that grow by a steady multiple, here from 150 thousand to 11.5 million a year, need a log axis, and the axis has to say that it is one. A last period that is not over yet looks like a fall unless it is marked. Given `works.csv` with a `year` and a `works` column, where 2026 holds only the count so far:

```console
$ python scripts/cw.py build --chart line --target vega-lite --data works.csv --x year --y works --title "Works doubled every year; 2026 is not over" --source "Library catalogue, October 2026" --log-y --partial-from 2026 --out works.vl.json
wrote works.vl.json (1596 chars)
$ python scripts/cw.py lint works.vl.json
lint: no findings
$ python scripts/cw.py render --target vega-lite --in works.vl.json --out works.svg > /dev/null
$ echo $?
0
```

The y axis title reads "works (log scale, each gridline 10 times the last)", and the segment into 2026 is dashed with a complete and partial key.

## Check a chart before you share it

`lint` reads a Vega-Lite spec and reports what would mislead. Here `truncated.vl.json` is a bar chart of the three regions whose y axis starts at 100, so the bars' lengths overstate the differences:

```console
$ python scripts/cw.py lint truncated.vl.json
fail: lie-factor: bar lengths on 'sales' do not start at zero: lie factor 4.33 (keep 0.95-1.05; set scale.zero true)
warn: small-data: 3 numbers: a sorted table may read better unless the question is a trend or shape (reader-set threshold)
warn: source-in-image: no source line in the image: add 'Source: X, year' as subtitle or footer (cw.py build --source), since charts are shared without their page (Engebretsen and Kennedy 2020 ch. 11)
$ echo $?
0
$ python scripts/cw.py --strict lint truncated.vl.json > /dev/null
$ echo $?
1
```

A `fail` exits 1 under `--strict`, so a script can stop on it. The warnings are rules of thumb, and here they ask for a table and a source line. The checks are listed on [Commands](Commands#lint).

## Any chart type, from the gallery

The [Gallery](Gallery) has one worked example for each of the 83 chart types, with its data or source in `examples/gallery/`. A chart that `build` draws takes two commands:

```console
$ python scripts/cw.py build --chart waterfall --target vega-lite --data examples/gallery/data/bridge.csv --x step --y change --title "New stores and prices lifted profit; costs took most of it back" --source "invented sample data" --out waterfall.vl.json
wrote waterfall.vl.json (1344 chars)
$ python scripts/cw.py render --target vega-lite --in waterfall.vl.json --out waterfall.png --scale 1.2 > /dev/null
$ echo $?
0
```

A chart `build` has no recipe for comes from a hand-written Vega-Lite spec or matplotlib script, rendered the same way. Copy the source and change its data:

```console
$ python scripts/cw.py render --target vega-lite --in examples/gallery/src/density.vl.json --out density.png --scale 1.2 > /dev/null
$ echo $?
0
$ python scripts/cw.py render --target matplotlib --in examples/gallery/src/chord.py --out chord.png
wrote chord.png (70492 bytes)
```

The matplotlib scripts write `<name>.png` into the folder `--out` names, so give `--out` the same file name. The script runs in the output folder; `--in` may be a relative path (since 1.9.0).

## Use the top pick in a script

`pick --json` gives the ranking as data:

```console
$ python scripts/cw.py pick --question "share of budget by department" --shape n,q --json | python -c "import json,sys; print(json.load(sys.stdin)['picks'][0]['slug'])"
donut
```

The donut's entry rules it out for more than five slices or for slices of similar size (`show donut --section not`), and the skill reads that section before it builds. A script that takes the top pick without that check gets what the score says.

## The same chart for several targets

Saved as `loop.sh`.

```sh
for t in mermaid terminal quickchart; do
  python scripts/cw.py build --chart bar --target $t --data regions.csv --x region --y sales --out "bar.$t.txt"
done
```

```console
$ sh loop.sh
wrote bar.mermaid.txt (256 chars)
wrote bar.terminal.txt (142 chars)
wrote bar.quickchart.txt (481 chars)
$ cat bar.terminal.txt
sales by region
North  ███████████████████████████    200
South  ██████████████████████████████ 225
East   █████████████████              130
```
