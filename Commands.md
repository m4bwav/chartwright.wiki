`cw.py` is the script both skills run. It lives at `scripts/cw.py`, imports only the Python standard library, and has launchers beside it: `cw.ps1` for PowerShell and `cw.sh` for a POSIX shell. Every transcript here ran from a fresh clone on 2026-12-20, on Linux with Python 3.13.18. The clone was version 1.7.1, from the branch that was merged the same day. The page was first written from Windows 11 runs of 0.8.4 on 2026-10-03, with Python 3.14.6 and again with 3.9.25, which had no renderers. Two blocks under [render](#render) still come from that 3.9 run and say so.

## Usage

<!-- outputs: skip (usage synopsis) -->
```text
python scripts/cw.py [--strict] [--json] COMMAND [options]
```

| Command | What it does |
|---|---|
| `index` | Compiles `kb/charts/*.md` and `kb/targets/*.md` into `kb/index.json` and `kb/INDEX.md`. |
| `validate` | Checks the knowledge base against `kb/SCHEMA.md`. |
| `list` | Lists chart types, optionally by family or target. |
| `show SLUG` | Prints chosen sections of a chart or target file. |
| `pick` | Ranks chart types for a question and a data shape. |
| `data FILE` | Profiles a CSV: column kinds, ranges and a shape guess. |
| `build` | Writes a chart for one target from a CSV. |
| `render` | Turns a built spec or script into the final file. |
| `new-chart SLUG` | Writes a chart file to fill in. |
| `new-target SLUG` | Writes a target file to fill in. |
| `note SLUG "text"` | Appends a dated note to a chart or target file. |
| `lint FILE ...` | Checks Vega-Lite specs for charts that misstate their data, with style warnings, and the tables of Markdown files. |
| `tested SLUG` | Records a platform test for a target. |
| `doctor` | Reports which renderers this machine has. |
| `targets` | Lists the render targets with their test status. |

| Global option | What it does |
|---|---|
| `--strict` | Exit 1 when a command reports a problem. Without it, problems are printed and the exit code is 0, except when a command that was asked for a file wrote none ([exit codes](#messages-and-exit-codes)). |
| `--json` | JSON output from `list` and `pick`. (`data` and `doctor` always print JSON.) |
| `-h`, `--help` | Help for the script, or for a command after its name. |

`--strict` and `--json` can go before or after the command name.

Running it with no command:

```console
$ python scripts/cw.py
usage: cw.py [-h] [--strict] [--json]
             {index,validate,list,show,pick,data,build,render,new-chart,new-target,note,doctor,lint,targets,tested} ...
cw.py: error: the following arguments are required: cmd
$ echo $?
2
```

On 0.8.4, Python 3.9 wrapped the usage line one word earlier, putting the `...` on a line of its own. That was not run again.

## data

```sh
python scripts/cw.py data FILE.csv
```

With `prices.csv` from [Home](Home#the-smallest-example):

```console
$ python scripts/cw.py data prices.csv
{
 "file": "prices.csv",
 "rows": 6,
 "columns": [
  {
   "name": "date",
   "kind": "time",
   "non_empty": 6,
   "first": "2026-01-01",
   "last": "2026-06-01"
  },
  {
   "name": "price",
   "kind": "q",
   "non_empty": 6,
   "min": 100.0,
   "max": 115.0
  }
 ],
 "shape_guess": "time,q",
 "warnings": []
}
```

How each kind is decided is on [How charts are picked and built](How-Charts-Are-Picked-And-Built#reading-a-csv-data).

Since 1.5.0 `data` also reports problems in the file under `warnings`: cells that hold only spaces, dates that do not parse, text in a number column, one value repeated so often that it looks like a default, empty cells, and rows that repeat the same key. The list is empty for a clean file. `tests/fixtures/dirty.csv` in the repository has most of them, and the end of its report reads:

```console
$ python scripts/cw.py data tests/fixtures/dirty.csv | tail -28
 "warnings": [
  {
   "code": "bad-dates",
   "column": "date",
   "message": "1 values in date column 'date' do not parse as dates (rows 6): fix them before charting"
  },
  {
   "code": "blank-strings",
   "column": "region",
   "message": "1 cells in 'region' hold only spaces: treat them as missing, not as a value"
  },
  {
   "code": "mixed-types",
   "column": "sales",
   "message": "'sales' is mostly numbers but 1 values are text (rows 5): a builder reads it as categories"
  },
  {
   "code": "fallback-value",
   "column": "score",
   "message": "64% of 'score' is exactly 0: check it is a real value and not a default for missing data (Cairo 2019 ch. 3; 30% is reader-set)"
  },
  {
   "code": "duplicate-keys",
   "column": "date,region,sales",
   "message": "1 rows repeat the same date, region, sales (rows 4): cw.py build sums them, which double-counts true duplicates; dedupe by key first or pass --agg"
  }
 ]
}
$ python scripts/cw.py --strict data tests/fixtures/dirty.csv > /dev/null
$ echo $?
1
```

With `--strict`, `data` exits 1 when the file has bad dates or duplicate keys.

## pick

| Option | What it does |
|---|---|
| `--question "..."` | The request in plain words. |
| `--shape S` | The data shape, such as `time,q`, `n,q` or `time,q*n` (`*n` means several series). `data` prints a guess. |
| `--series N` | How many series, checked against each chart's limit. |
| `--categories N` | How many categories, checked against each chart's limit. |
| `--target T` | The target, so charts it cannot draw drop down the list. |
| `--top N` | How many to print. The default is 3. |

```console
$ python scripts/cw.py pick --question "line graph, time on x, price on y" --shape time,q
1. line (16.0): Line chart - How does a value change over time, and how do a few series compare as they change?
   why: named in request; goals: line, over time, price, time; shape time,q
2. step (8.25): Step chart - When did a level change, and what was it in between?
   why: goals: over time, price, time; shape time,q
3. ridgeline (7.75): Ridgeline plot - How does the shape of a distribution shift across many ordered groups, such as months, years or dose levels?
   why: goals: line, over time, time; shape time,q
```

With `--json`, the same ranking with the goal words it used and a hint for the next step:

```console
$ python scripts/cw.py pick --question "how to show signup drop-off" --top 1 --json
{
 "question": "how to show signup drop-off",
 "goals": [
  "stages",
  "flow",
  "how",
  "signup",
  "drop-off"
 ],
 "shape": null,
 "picks": [
  {
   "slug": "alluvial",
   "name": "Alluvial diagram",
   "score": 6.5,
   "why": [
    "goals: flow, stages",
    "family flow"
   ],
   "warnings": [],
   "family": "flow",
   "question": "How do groups redistribute across the categories of several ordered variables?"
  }
 ],
 "next": "cw.py show <slug> --section when not substitutes; then cw.py build ...; palette and marks: the dataviz skill when present"
}
```

Since 1.4.0 a pick can carry a caution. A question about how much, or which ranks first, gets `precision-on-area` on charts that encode by area or shade, and a question with no place in it gets `map-not-needed` on maps:

```console
$ python scripts/cw.py pick --question "which state has the most sales" --shape geo,q --top 2
1. bubble-map (6.75): Bubble map - How much of something is at each place?
   why: goals: most; secondary family; shape geo,q
   warn: precision-on-area: the question asks how much or which ranks, which area and shade answer poorly; use a sorted bar or dot plot (a small locator map at most) (Cairo 2013 ch. 2, 6)
2. choropleth (6.75): Choropleth map - How does a rate or ratio vary across regions?
   why: goals: state; secondary family; shape geo,q
   warn: precision-on-area: the question asks how much or which ranks, which area and shade answer poorly; use a sorted bar or dot plot (a small locator map at most) (Cairo 2013 ch. 2, 6)
```

The JSON pick above shows why the skill reads the chart entry before building: the question was about a funnel, and with no `--shape` the flow charts tie with it on goal words. The scoring is on [How charts are picked and built](How-Charts-Are-Picked-And-Built#choosing-a-chart-pick).

## show

```sh
python scripts/cw.py show SLUG --section when not substitutes
```

`--section` takes any of `when`, `not`, `substitutes`, `evidence`, `accessibility`, `build`, `notes` and `all`; the default is `when not substitutes`. `--target T` with `build` prints only that target's recipe:

````console
$ python scripts/cw.py show pie --section build --target mermaid
# Pie chart (pie)
family: part-to-whole  shapes: ['n,q']  caps: series 0 / categories 5  evidence: medium  popularity: core

## Build: mermaid
```mermaid
pie showData
    title Traffic by device
    "Mobile" : 58
    "Desktop" : 34
    "Tablet" : 8
```

`cw.py build --chart pie --target mermaid --data traffic.csv --x device --y visits`. Slices draw in input order, so sort the data descending first; `showData` prints values (`--flag showData`); one line per name, since a second slice with the same name is dropped (the builder adds such rows up); the title takes no quotes; colours come from the theme only.
````

A slug that is neither a chart nor a target:

```console
$ python scripts/cw.py show piechart
no chart or target 'piechart'
$ echo $?
0
$ python scripts/cw.py --strict show piechart
no chart or target 'piechart'
$ echo $?
1
```

## list

`--family F` keeps charts whose main or secondary family is F. `--target T` keeps charts that T can draw in any way. With no options it lists all 83, one per line:

```console
$ python scripts/cw.py list | wc -l
83
```

## build

| Option | What it does |
|---|---|
| `--chart SLUG` | The chart type. Required. |
| `--target T` | One of the 16 targets on [Render targets](Render-Targets). Required. |
| `--data FILE` | The CSV. Required. `--in` is the same option (since 1.9.0). |
| `--x COL`, `--y COL` | The columns for the two axes. Required, except that a histogram needs only `--x`. |
| `--series COL` | A column that splits the rows into series. In some charts it has another role: the target of a sankey, the row of a heatmap, the size of a bubble, the label of a quadrant. |
| `--y2 COL` | A second number column: a bullet's target, a range band's upper bound, a dumbbell's second end. |
| `--title T` | The chart title. The default is `<y> by <x>`. |
| `--out FILE` | Write to a file instead of standard output. |
| `--png FILE` | For `matplotlib`, `pptx`, `xlsx` and `docx`: the file the generated script will write. For other targets it does nothing and a note says so: draw the file with `render`. |
| `--html` | Wrap a web spec in a standalone page (vega-lite, plotly, chartjs, echarts, observable-plot). |
| `--agg sum\|mean\|none` | How repeated x values within a series combine. The default is `sum`. Charts that draw every row (scatter, bubble, box plot, histogram, strip, beeswarm, connected scatter) keep the rows as they are. |
| `--source "X, year"` | Vega-Lite and docx: a `Source: X, year` line under the title, inside the image. |
| `--highlight-latest` | Vega-Lite line and step charts: a dot and a label on the newest point only. |
| `--forecast-from X` | Vega-Lite line and step charts: the x value where a forecast starts. The line is dashed from there, with an actual and forecast key. |
| `--partial-from X` | Vega-Lite line and step charts: the x value where an unfinished period starts. It is dashed, with a complete and partial key. |
| `--log-y` | Vega-Lite line, step and scatter charts: a log y axis, named as one in the axis title. |
| `--flag F ...` | `namedSeries` (Mermaid: the header `xychart` and a name even for a single series), `showData` (Mermaid: the values on pies and bars), `dataByUrl` (Vega-Lite reads the CSV by its file name instead of holding the values), `container` (Vega-Lite fills the width of its container instead of 600 pixels), `total` and `keepOrder` ([tables](#tables)). |

To standard output:

```console
$ python scripts/cw.py build --chart bar --target quickchart --data regions.csv --x region --y sales
![sales by region](https://quickchart.io/chart?version=4&w=800&h=400&c=%7B%22type%22%3A%22bar%22%2C%22data%22%3A%7B%22labels%22%3A%5B%22North%22%2C%22South%22%2C%22East%22%5D%2C%22datasets%22%3A%5B%7B%22label%22%3A%22sales%22%2C%22data%22%3A%5B200.0%2C225.0%2C130.0%5D%7D%5D%7D%2C%22options%22%3A%7B%22responsive%22%3Atrue%2C%22plugins%22%3A%7B%22title%22%3A%7B%22display%22%3Atrue%2C%22text%22%3A%22sales%20by%20region%22%7D%2C%22legend%22%3A%7B%22display%22%3Afalse%7D%7D%7D%7D)
```

To a file, then rendered:

```console
$ python scripts/cw.py build --chart grouped-bar --target vega-lite --data sales.csv --x region --y sales --series product --out chart.vl.json
wrote chart.vl.json (907 chars)
$ python scripts/cw.py render --target vega-lite --in chart.vl.json --out chart.svg
wrote chart.svg (9909 bytes)
$ python scripts/cw.py render --target vega-lite --in chart.vl.json --out chart.png
wrote chart.png (92446 bytes)
```

As a page that loads Vega from a CDN:

```console
$ python scripts/cw.py build --chart grouped-bar --target vega-lite --data sales.csv --x region --y sales --series product --html --out chart.html
wrote chart.html (1379 chars)
$ head -c 300 chart.html
<!doctype html><html><head><meta charset="utf-8"><title>sales by region</title>
<script src="https://cdn.jsdelivr.net/npm/vega@6"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-lite@6"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-embed@7"></script>
<style>body{font-family:syste
```

A line with its source and its latest value marked, and the same line with a forecast. Both pass `lint` (below) with nothing to report. On any other target the three options are ignored with a note:

```console
$ python scripts/cw.py build --chart line --target vega-lite --data prices.csv --x date --y price --title "Prices rose 12% in the first half" --source "Shop ledger, 2026" --highlight-latest --out line.vl.json
wrote line.vl.json (2048 chars)
$ python scripts/cw.py lint line.vl.json
lint: no findings
$ python scripts/cw.py build --chart line --target vega-lite --data prices.csv --x date --y price --title "Prices are forecast to ease after April" --source "Shop ledger, 2026" --forecast-from 2026-05-01 --out forecast.vl.json
wrote forecast.vl.json (1367 chars)
$ python scripts/cw.py lint forecast.vl.json
lint: no findings
$ python scripts/cw.py build --chart bar --target mermaid --data prices.csv --x date --y price --source "Shop ledger, 2026" | grep "^note"
note: --source left out: only vega-lite and docx know it; add by hand for other targets
```

A log axis and an unfinished last year, from a `works.csv` with a `year` and a `works` column:

```console
$ python scripts/cw.py build --chart line --target vega-lite --data works.csv --x year --y works --title "Works doubled every year; 2026 is not over" --source "Library catalogue, October 2026" --log-y --partial-from 2026 --out works.vl.json
wrote works.vl.json (1596 chars)
$ python scripts/cw.py lint works.vl.json
lint: no findings
$ python scripts/cw.py render --target vega-lite --in works.vl.json --out works.svg > /dev/null
$ echo $?
0
```

Since 1.7.1 the Vega-Lite builder takes the dot plot by its knowledge base slug, `dot-plot`, as well as `dot`:

```console
$ python scripts/cw.py build --chart dot-plot --target vega-lite --data regions.csv --x region --y sales --out dot.vl.json
wrote dot.vl.json (509 chars)
```

A command for every chart type, with the picture it makes, is in the [Gallery](Gallery).

### Tables

Since 1.8.0 `--chart table` writes a table for `--target markdown`, `html` or `terminal`. Give several measures as `--y cost,wait`, or spread one measure over a second column with `--series`. These two ran on 2026-12-22 with 1.8.0. `sites.csv` holds a `site`, a `year`, a `cost` and a `wait` such as `12 ms`:

```console
$ python scripts/cw.py build --chart table --target markdown --data sites.csv --x site --y cost --series year --flag total
| site | 2025 | 2026 | Total |
|---|---:|---:|---:|
| Quito | 98,200.25 | 91,000.00 | 189,200.25 |
| Oslo | 1,284.50 | 1,310.00 | 2,594.50 |
| Lima | – | 640.00 | 640.00 |
| **Total** | **99,484.75** | **92,950.00** | **192,434.75** |
$ python scripts/cw.py build --chart table --target terminal --data sites.csv --x site --y cost,wait --agg mean --title "Cost and wait, average of the years" 2>/dev/null
Cost and wait, average of the years

site         cost  wait (ms)
────────────────────────────
Quito  94,600.125      290.0
Oslo    1,297.250       10.5
Lima      640.000        7.0
```

Numbers stand right with one count of decimals, and a repeated unit moves into the header. Codes and years stay text. Rows and columns are ranked by value unless their labels have an order of their own, such as years; `--flag keepOrder` leaves the file's order. `--flag total` adds sums, but never of rates or averages. `--decimals N` sets the decimals, `--source` writes a line below the table, and `--html` makes a page of the `html` target.

## render

```sh
python scripts/cw.py render --target T --in SPEC --out FILE
```

| Target | `--in` | `--out` |
|---|---|---|
| vega-lite | a spec | `.svg`, `.png`, `.pdf` or `.html` (`--scale`, default 2, sets the PNG's pixel ratio) |
| mermaid | a `.mmd` file, or a Markdown file holding a `mermaid` block | `.svg` or `.png` |
| matplotlib, pptx, xlsx, docx | the script `build` wrote | the file the script writes (`--png` at build time) |
| plotly, chartjs, echarts, observable-plot | a spec | an `.html` page |
| d2, plantuml | the text `build` wrote | `.svg` or `.png` |

A script target:

```console
$ python scripts/cw.py build --chart bar --target matplotlib --data regions.csv --x region --y sales --out chart.py --png chart.png
wrote chart.py (408 chars)
$ python scripts/cw.py render --target matplotlib --in chart.py --out chart.png
wrote chart.png (22723 bytes)
```

Without the renderer, as on the Python 3.9 run of 0.8.4 on Windows, the script's own error comes back and no file is written:

<!-- outputs: skip (from the Python 3.9 run of 2026-10-03 on Windows, which had no renderers; not repeated on 2026-12-20) -->
```console
$ python scripts/cw.py render --target matplotlib --in chart.py --out chart.png
Traceback (most recent call last):
  File "<work>\chart.py", line 1, in <module>
    import matplotlib
ModuleNotFoundError: No module named 'matplotlib'
```

and for Vega-Lite:

<!-- outputs: skip (from the Python 3.9 run of 2026-10-03 on Windows, which had no renderers; not repeated on 2026-12-20) -->
```console
$ python scripts/cw.py render --target vega-lite --in chart.vl.json --out chart.png
vl_convert missing: pip install vl-convert-python
```

Both exit 1, because no file was made (up to 1.8.0 the exit code was 0). A format Vega-Lite cannot write:

```console
$ python scripts/cw.py render --target vega-lite --in chart.vl.json --out chart.gif
vega-lite renders svg, png, pdf, html
```

## lint

```sh
python scripts/cw.py lint SPEC.vl.json [SPEC ...] [--dashboard]
python scripts/cw.py lint NOTES.md [--fix]
```

`lint` reads Vega-Lite specs, the ones `build` writes or your own, and reports two levels. A `fail` means the chart misstates the data: bars or areas that do not start at zero (`lie-factor`), dates with uneven steps on an axis that spaces them evenly (`uneven-time`), or a size scale that squares the value (`area-scale`). A `warn` is a style rule or a threshold from a book, such as unsorted bars, a legend for one series, a rainbow colour scale, a log axis that is not named as one, labels with an order of their own that would be drawn from A to Z (`label-order`), or no source line in the image. Without `--strict` the exit code is 0 either way; with it, a `fail` exits 1 and a `warn` does not.

Here `truncated.vl.json` is a three-bar chart of the regional sales with its y axis set to run from 100 to 240:

```console
$ python scripts/cw.py lint tests/fixtures/lint/good-bar-sorted.vl.json
lint: no findings
$ python scripts/cw.py lint tests/fixtures/lint/bad-unsorted-bars.vl.json
warn: unsorted-bars: 12 categories of 'region' in default (alphabetical) order: sort by the value the message is about, e.g. "sort": "-x" (Knaflic et al. 2024 ch. 5; the 5-category threshold is reader-set)
$ echo $?
0
$ python scripts/cw.py lint truncated.vl.json
fail: lie-factor: bar lengths on 'sales' do not start at zero: lie factor 4.33 (keep 0.95-1.05; set scale.zero true)
warn: small-data: 3 numbers: a sorted table may read better (cw.py build --chart table) unless the question is a trend or shape (reader-set threshold)
warn: source-in-image: no source line in the image: add 'Source: X, year' as subtitle or footer (cw.py build --source), since charts are shared without their page (Engebretsen and Kennedy 2020 ch. 11)
$ echo $?
0
$ python scripts/cw.py --strict lint truncated.vl.json > /dev/null
$ echo $?
1
$ python scripts/cw.py lint tests/fixtures/lint/good-bar-sorted.vl.json tests/fixtures/lint/good-line-monthly.vl.json
lint: no findings
```

Several specs are checked together, which adds checks across them: one colour meaning two things, one thing in two colours, and mixed chart types. `--dashboard` does the same for the panels of one concatenated spec. Neither was run with a failing case for this page.

### Markdown files

Since 1.8.0 `lint` also reads the tables of a Markdown file. It names number columns that are not right-aligned, mixed decimals, mixed units, and rows whose last cells GitHub drops. A pipe inside backticks still ends a cell, so the first row below shows two of its three cells on the page. `--fix` right-aligns the number columns and puts the missing backslash before such a pipe; every other byte stays.

```console
$ cat options.md
# Options

| option | default ms | note |
|---|---|---|
| `--mode fast|safe` | 12.5 | two values |
| `--wait` | 300 | |
| `--grace` | 7.25 | |
$ python scripts/cw.py lint options.md
options.md:5: fail: lost-cells: 4 cells for 3 columns, so GitHub drops 'two values': write a pipe inside a cell as \|, in backticks too (cw.py lint --fix does those)
$ python scripts/cw.py lint options.md --fix
options.md: number columns right-aligned: 1, rows repaired: 1
lint: no findings
```

Use `--fix` for pages GitHub renders. A Jekyll site needs no escape inside backticks and would show the backslash.

## Authoring commands

These change the knowledge base in place, in the `kb/` folder beside the script, whatever folder you run them from. In a Claude Code install that is the plugin's cached copy, which an update replaces, so make such changes in a clone. Afterwards, run `validate` and `index`.

`note` appends a dated line under the file's `## Notes` heading, adding the heading if there is none:

```console
$ python scripts/cw.py note pie "fine for two slices when the question is majority"
noted in pie.md: - 2026-12-20: fine for two slices when the question is majority
$ tail -2 kb/charts/pie.md
- 2026-09-18: Sort slices largest first, starting at 12 o'clock.
- 2026-12-20: fine for two slices when the question is majority
```

`tested` adds an entry to a target's `tested:` list (replacing `untested`) and a dated note:

```console
$ python scripts/cw.py tested d2 --platform Linux "d2 0.7 rendered an SVG of a five-node network"
recorded in d2.md: Linux 2026-12-20: d2 0.7 rendered an SVG of a five-node network; run cw.py index
```

`new-chart SLUG --name N --family F [--shapes S ...] [--force]` writes a chart file with TODOs to fill in. The family must be one of the 13 listed on [How charts are picked and built](How-Charts-Are-Picked-And-Built#choosing-a-chart-pick). It refuses a slug that exists unless `--force` is given, and `validate --strict` fails until the TODOs are gone. Paths print with the platform's separator; this run was on Linux:

```console
$ python scripts/cw.py new-chart horizon --name "Horizon chart" --family change-over-time --shapes time,q*n
<work>/kb/charts/horizon.md exists (use --force)
$ python scripts/cw.py new-chart spiral --name "Spiral plot" --family change-over-time --shapes time,q
wrote <work>/kb/charts/spiral.md; fill the TODOs, then cw.py validate && cw.py index
$ python scripts/cw.py --strict validate
1 problem(s):
  - spiral.md: contains TODO
$ echo $?
1
$ python scripts/cw.py index
indexed 84 charts, 16 targets -> kb/index.json, kb/INDEX.md
```

`new-target SLUG --name N --kind markdown|web|image|office|terminal [--force]` writes a target file. Every chart file then needs a support line for it, 83 of them here, and the new file needs a `tested:` line, which the stub leaves out:

```console
$ python scripts/cw.py new-target svgsketch --name "Hand-drawn SVG" --kind image
wrote <work>/kb/targets/svgsketch.md
$ python scripts/cw.py validate | grep -c "no support entry for target 'svgsketch'"
83
$ python scripts/cw.py validate | tail -1
  - svgsketch.md: missing frontmatter 'tested'
```

## index and validate

```console
$ python scripts/cw.py --strict validate
ok: 83 charts, 16 targets valid
$ echo $?
0
```

`index` rewrites `kb/INDEX.md` and `kb/index.json`, including the date in the index's header, so running it changes those files even when nothing else changed. Never edit either file by hand.

## doctor and targets

`doctor` is on [Getting started](Getting-Started#check-the-install) and `targets` on [Render targets](Render-Targets#the-16-targets).

## Messages and exit codes

| Code | When |
|---|---|
| 0 | Success, and also a problem the command reports, unless `--strict`. |
| 1 | `render`, or `build` with `--out`, wrote no file (since 1.9.0, with or without `--strict`). With `--strict`: any problem, such as a missing file or column, an unknown slug or target, a failed render, or validate findings. |
| 2 | An argument error from argparse: no command, an unknown command, a missing required option, a bad choice. Always, with or without `--strict`. |

Common messages, as printed:

```console
$ python scripts/cw.py build --chart line --target mermaid --data nothere.csv --x date --y price
note: [Errno 2] No such file or directory: 'nothere.csv'
$ echo $?
0
$ python scripts/cw.py build --chart line --target mermaid --data prices.csv --x day --y price
column 'day' not in ['date', 'price']
$ echo $?
0
$ python scripts/cw.py --strict build --chart line --target mermaid --data prices.csv --x day --y price
column 'day' not in ['date', 'price']
$ echo $?
1
$ python scripts/cw.py build --chart line --target svg --data prices.csv --x date --y price
unknown target 'svg' (mermaid, vega-lite, plotly, chartjs, matplotlib, terminal, echarts, pptx, xlsx, quickchart, plantuml, d2, observable-plot, gsheets, docx)
$ python scripts/cw.py build --chart heatmap --target mermaid --data prices.csv --x date --y price
note: mermaid has no recipe for 'heatmap'; use an image target (cw.py show heatmap --section build)
$ python scripts/cw.py build --chart linechart --target mermaid --data prices.csv --x date --y price
note: mermaid has no recipe for 'linechart'; use an image target (cw.py show linechart --section build)
$ python scripts/cw.py build --chart line --target mermaid --data prices.csv --x date --y price --html
--html applies to vega-lite, plotly, chartjs, echarts, observable-plot
```

`build` does not check the chart slug against the knowledge base, so a misspelt slug (`linechart`) gets the same message as a real chart the target has no builder for. `cw.py list` shows the slugs.

## Where each message goes

Everything goes to standard output, problems included, except two things: the note about combined repeated x values from `build` goes to standard error, and so do argparse's usage and error lines.

```console
$ python scripts/cw.py build --chart bar --target terminal --data sales.csv --x region --y sales 2>/dev/null
sales by region
North  ███████████████████████████    200
South  ██████████████████████████████ 225
East   █████████████████              130
```

Output is written as UTF-8 whatever the console's code page, so the block characters print on a Windows console.
