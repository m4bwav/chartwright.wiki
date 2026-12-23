<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `cw.py` 1.9.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`index`](#index) | compile kb/charts and kb/targets into kb/index.json and kb/INDEX.md |
| [`validate`](#validate) | lint the knowledge base against kb/SCHEMA.md |
| [`list`](#list) | chart types with their family and the question each one answers |
| [`show`](#show) | sections of a chart or target file |
| [`pick`](#pick) | ranked charts for a question, with reasons and warnings |
| [`data`](#data) | profile a CSV: column kinds, ranges, a guess at the shape, problems to settle first |
| [`build`](#build) | turn a CSV and column names into a chart for one target |
| [`render`](#render) | draw a built spec, or run a built script |
| [`new-chart`](#new-chart) | start a chart file from the template |
| [`new-target`](#new-target) | start a target file from the template |
| [`note`](#note) | append a dated note to a chart or target file |
| [`doctor`](#doctor) | which renderers this machine has |
| [`lint`](#lint) | integrity checks on Vega-Lite specs (lie factor, uneven time, colour; several specs or --dashboard adds cross-panel checks) and on the tables of Markdown files |
| [`targets`](#targets) | list the render targets and how often each was tested |
| [`tested`](#tested) | record a platform test for a target |

## Options for every command

```text
usage: cw.py [-h] [--strict] [--json]
             {index,validate,list,show,pick,data,build,render,new-chart,new-target,note,doctor,lint,targets,tested} ...

cw.py - chartwright command line. Pure standard library, Windows/macOS/Linux.

The agent reads kb/INDEX.md (compact) instead of the whole knowledge base, asks
`pick` for a ranked, reasoned recommendation, asks `show` for only the sections it
needs, and asks `build` to turn a CSV plus column names into a chart spec so the
data never has to pass through the model. list, pick and lint print JSON with
--json, data and doctor always do. Every command fails soft (exit 0 with a note)
unless --strict; asked for a file (`render`, `build --out`), it exits 1 when it wrote none.

Commands
  index                         compile kb/charts/*.md + kb/targets/*.md -> kb/index.json, kb/INDEX.md
  validate                      lint the knowledge base against kb/SCHEMA.md
  list [--family F] [--target T]
  show <slug> [--section S ...] [--target T]     S in: when, not, substitutes, evidence, accessibility, build, notes, all
  pick --question "..." [--shape "time,q"] [--series N] [--categories N] [--target T] [--top 3]
  data FILE.csv                 profile a CSV (column kinds, ranges, shape guess) without reading it into the model
  build --chart SLUG --target T --data FILE.csv --x COL --y COL [--series COL] [--title T] [--out FILE] [--html]
                                --chart table: --target markdown|html|terminal, --y one or more columns, --flag total keepOrder
  render --target T --in SPEC --out FILE          vega-lite -> svg/png/pdf/html (vl_convert); mermaid -> svg/png (mmdc); matplotlib -> runs the script
  new-chart SLUG --name N --family F [--shapes ...]
  new-target SLUG --name N --kind K
  note SLUG "text"              append a dated note to the chart (or target) file
  tested SLUG --platform P "text"   record that a target was tested on a platform
  lint SPEC.json                integrity checks on a Vega-Lite spec (--strict: exit 1 on a fail finding)
  lint NOTES.md [--fix]         the number columns of every Markdown table; --fix right-aligns them
  doctor                        which renderers are available on this machine
  targets                       list render targets

positional arguments:
  {index,validate,list,show,pick,data,build,render,new-chart,new-target,note,doctor,lint,targets,tested}
    index               compile kb/charts and kb/targets into kb/index.json and kb/INDEX.md
    validate            lint the knowledge base against kb/SCHEMA.md
    list                chart types with their family and the question each one answers
    show                sections of a chart or target file
    pick                ranked charts for a question, with reasons and warnings
    data                profile a CSV: column kinds, ranges, a guess at the shape, problems to
                        settle first
    build               turn a CSV and column names into a chart for one target
    render              draw a built spec, or run a built script
    new-chart           start a chart file from the template
    new-target          start a target file from the template
    note                append a dated note to a chart or target file
    doctor              which renderers this machine has
    lint                integrity checks on Vega-Lite specs (lie factor, uneven time, colour;
                        several specs or --dashboard adds cross-panel checks) and on the tables of
                        Markdown files
    targets             list the render targets and how often each was tested
    tested              record a platform test for a target

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems
  --json                list, pick, lint: print JSON instead of text
```

## index

Compile kb/charts and kb/targets into kb/index.json and kb/INDEX.md

<details><summary>Usage and options</summary>

```text
usage: cw.py index [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## validate

Lint the knowledge base against kb/SCHEMA.md

<details><summary>Usage and options</summary>

```text
usage: cw.py validate [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## list

Chart types with their family and the question each one answers

<details><summary>Usage and options</summary>

```text
usage: cw.py list [-h] [--family FAMILY] [--target TARGET]

options:
  -h, --help       show this help message and exit
  --family FAMILY  only this family, e.g. ranking
  --target TARGET  only charts this target can draw
```

</details>

## show

Sections of a chart or target file

<details><summary>Usage and options</summary>

```text
usage: cw.py show [-h] [--section [SECTION ...]] [--target TARGET] slug

positional arguments:
  slug                  chart or target, as 'list' and 'targets' print it

options:
  -h, --help            show this help message and exit
  --section [SECTION ...]
                        when, not, substitutes, evidence, accessibility, build, notes or all
                        (default when not substitutes)
  --target TARGET       with --section build: only the recipe for this target
```

</details>

## pick

Ranked charts for a question, with reasons and warnings

<details><summary>Usage and options</summary>

```text
usage: cw.py pick [-h] [--question QUESTION] [--shape SHAPE] [--series SERIES]
                  [--categories CATEGORIES] [--target TARGET] [--top TOP]

options:
  -h, --help            show this help message and exit
  --question QUESTION   what the reader wants to know, in plain words
  --shape SHAPE         column kinds, e.g. time,q or n,n,q ('data' guesses them)
  --series SERIES       number of series, held against the cap of each chart
  --categories CATEGORIES
                        number of categories, held against the cap of each chart
  --target TARGET       mark down charts this target cannot draw well
  --top TOP             how many picks to print (default 3)
```

</details>

## data

Profile a CSV: column kinds, ranges, a guess at the shape, problems to settle first

<details><summary>Usage and options</summary>

```text
usage: cw.py data [-h] data

positional arguments:
  data        the CSV file

options:
  -h, --help  show this help message and exit
```

</details>

## build

Turn a CSV and column names into a chart for one target

<details><summary>Usage and options</summary>

```text
usage: cw.py build [-h] --chart CHART --target TARGET --data DATA --x X [--y Y] [--series SERIES]
                   [--y2 Y2] [--title TITLE] [--out OUT] [--png PNG] [--html] [--flag [FLAG ...]]
                   [--source SOURCE] [--decimals N] [--forecast-from FORECAST_FROM]
                   [--highlight-latest] [--partial-from PARTIAL_FROM] [--log-y]
                   [--agg {sum,mean,none}]

options:
  -h, --help            show this help message and exit
  --chart CHART         chart slug from 'list', or table
  --target TARGET       where it will be drawn: markdown, vega-lite, pptx and so on (see
                        'targets'); table: markdown, html, terminal
  --data, --in DATA     the CSV file
  --x X                 column of categories or times; scatter and bubble: the first number
  --y Y                 column of values; table: one or more, with commas between them; not needed
                        for histogram (it counts --x)
  --series SERIES       column that splits the values into series; sankey: the target, heatmap:
                        the row, bubble: the size, quadrant: the label
  --y2 Y2               second numeric column: bullet target, range-band upper bound
  --title TITLE         chart title (default 'y by x')
  --out OUT             file to write (default: print the chart)
  --png PNG             matplotlib/pptx/xlsx/docx: the file the generated script writes
                        (chart.png, chart.pptx, chart.xlsx, chart.docx)
  --html                wrap a web spec in a standalone page
  --flag [FLAG ...]     mermaid: showData, namedSeries; vega-lite: dataByUrl, container; table:
                        total, keepOrder
  --source SOURCE       vega-lite/docx: 'Source: X, year' subtitle inside the image; table: a line
                        below it
  --decimals N          table: decimals of every number column (default: those of the data)
  --forecast-from FORECAST_FROM
                        vega-lite line/multi-line/step: x value where the forecast starts (dashed
                        from there)
  --highlight-latest    vega-lite line/multi-line/step: dot and label on the newest point only
  --partial-from PARTIAL_FROM
                        vega-lite line/multi-line/step: x value where an incomplete period starts
                        (dashed, labelled 'partial')
  --log-y               vega-lite line/multi-line/step/scatter: log y axis, titled as such
  --agg {sum,mean,none}
                        how rows with the same category and series combine (default sum; charts
                        that draw every row, such as scatter and boxplot: none)
```

</details>

## render

Draw a built spec, or run a built script

<details><summary>Usage and options</summary>

```text
usage: cw.py render [-h] --target TARGET --in INFILE --out OUT [--scale SCALE]

options:
  -h, --help       show this help message and exit
  --target TARGET  the target it was built for
  --in INFILE      the spec or script
  --out OUT        file to write; the ending picks the format (svg, png, pdf, html)
  --scale SCALE    vega-lite png: size factor (default 2)
```

</details>

## new-chart

Start a chart file from the template

<details><summary>Usage and options</summary>

```text
usage: cw.py new-chart [-h] --name NAME
                       --family {deviation,correlation,ranking,distribution,change-over-time,magnitude,part-to-whole,spatial,flow,hierarchy,relationship,single-value,table}
                       [--shapes [SHAPES ...]] [--force]
                       slug

positional arguments:
  slug                  file name without .md

options:
  -h, --help            show this help message and exit
  --name NAME           the name a reader sees
  --family {deviation,correlation,ranking,distribution,change-over-time,magnitude,part-to-whole,spatial,flow,hierarchy,relationship,single-value,table}
                        the family it belongs to
  --shapes [SHAPES ...]
                        column kinds it takes, e.g. n,q time,q
  --force               overwrite an existing file
```

</details>

## new-target

Start a target file from the template

<details><summary>Usage and options</summary>

```text
usage: cw.py new-target [-h] --name NAME --kind {markdown,web,image,office,terminal} [--force]
                        slug

positional arguments:
  slug                  file name without .md

options:
  -h, --help            show this help message and exit
  --name NAME           the name a reader sees
  --kind {markdown,web,image,office,terminal}
                        the kind of output
  --force               overwrite an existing file
```

</details>

## note

Append a dated note to a chart or target file

<details><summary>Usage and options</summary>

```text
usage: cw.py note [-h] slug text

positional arguments:
  slug        chart or target
  text        the note

options:
  -h, --help  show this help message and exit
```

</details>

## doctor

Which renderers this machine has

<details><summary>Usage and options</summary>

```text
usage: cw.py doctor [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## lint

Integrity checks on Vega-Lite specs (lie factor, uneven time, colour; several specs or --dashboard adds cross-panel checks) and on the tables of Markdown files

<details><summary>Usage and options</summary>

```text
usage: cw.py lint [-h] [--fix] [--dashboard] spec [spec ...]

positional arguments:
  spec         Vega-Lite JSON or Markdown files

options:
  -h, --help   show this help message and exit
  --fix        Markdown files GitHub renders: right-align number columns and escape pipes inside
               backticks, in place (a Jekyll site needs no escape there)
  --dashboard  lint each concat panel and check colours and chart types across panels
```

</details>

## targets

List the render targets and how often each was tested

<details><summary>Usage and options</summary>

```text
usage: cw.py targets [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## tested

Record a platform test for a target

<details><summary>Usage and options</summary>

```text
usage: cw.py tested [-h] --platform PLATFORM slug text

positional arguments:
  slug                 the target
  text                 what was drawn, with which version

options:
  -h, --help           show this help message and exit
  --platform PLATFORM  Windows, macOS, Linux, or a host name
```

</details>
