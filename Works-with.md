chartwright works on its own. These plugins either call it or are called by it. For each one, this page covers what passes between them, an example, and when the pair is worth having.

## everscout

[everscout](https://github.com/m4bwav/everscout): everscout's `stats export --charts` hands its CSV to chartwright and links the charts from the report.

**Handoff.** everscout writes `DATA/stats/export.csv`. With chartwright installed, `--charts` runs its builds into `DATA/reports/charts/`, and the report links them. Without chartwright, the report links the CSV.

**Example.** A quarterly scout review: mentions per week by source as a line chart, and new tools by category as a bar chart, built and linked without hand-written chart code.

**Use both when** a scout has been running long enough to have a trend worth seeing.

## askwright

[askwright](https://github.com/m4bwav/askwright): A decision that turns on numbers is easier with a chart in the question. chartwright renders a PNG or SVG, and askwright puts it beside the options.

**Handoff.** chartwright builds the chart for the image target (PNG or SVG), and askwright embeds it in the question with the options and a recommended pick.

**Example.** "Which hosting plan?" goes out with a cost-over-time line for each plan beside the choice.

**Use both when** the person would otherwise have to read a table to decide.

## tokenwright

[tokenwright](https://github.com/m4bwav/tokenwright): tokenwright's `tw.py` measures where a session's tokens went. chartwright turns that into a chart, so the expensive turns are easy to see.

**Handoff.** `tw.py` reports per turn or per tool. chartwright reads the output as data and picks a chart (a bar chart of tokens by tool, or a line of context size over turns).

**Example.** After an expensive session, a line chart shows context growing in a steep step at the turn a large file was read, which tells you which habit to fix.

**Use both when** you are tuning a workflow's cost and want to show the result.

## fractalwright

[fractalwright](https://github.com/m4bwav/fractalwright): fractalwright's dimension measurements become log-log box-counting plots through chartwright.
