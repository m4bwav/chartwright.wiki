chartwright's version is the `version` in `.claude-plugin/plugin.json`. Each version has a git tag (`v1.7.0`), and from 0.3.0 on most have a GitHub Release. The skills and the knowledge base keep their own detailed changelogs in `skills/*/CHANGELOG.md`; the root [CHANGELOG](https://github.com/m4bwav/chartwright/blob/master/CHANGELOG.md) has a paragraph per version.

## Every version

Dates are the tag dates up to 0.8.4 and the changelog's dates from 0.8.5 on. No version breaks an earlier command line. 1.9.0 changes two exit codes: `render` and `build --out` exit 1 instead of 0 when they wrote no file.

| Version | Date | What changed for users |
|---|---|---|
| 1.9.0 | 2026-12-22 | `build` was checked on files with known answers in every target, and many charts did not show the data: repeated categories were dropped or added up, values from a million up broke Mermaid, months ran from A to Z in Vega-Lite, and more ([the list](https://github.com/m4bwav/chartwright/blob/master/CHANGELOG.md)). Build charts from such files again. `render` no longer deletes an `.mmd` file of yours, and it exits 1 when it made no file; so does `build --out`. New warning `label-order`. |
| 1.8.0 | 2026-12-22 | [Tables](Commands#tables) for Markdown, HTML and the terminal, and a [lint with a fix](Commands#markdown-files) for the tables of Markdown files. Small multiples rank their panels by value and wrap after three. New warnings for panels with scales of their own, panels from A to Z, and maps in a series with different classes. |
| 1.7.3 | 2026-12-21 | The Mermaid renderer that `npx` runs is pinned to 12.2.0. |
| 1.7.2 | 2026-12-21 | Plotly pages load plotly.js 4.3.1, which has two security fixes. |
| 1.7.1 | 2026-12-20 | The [Gallery](Gallery): an example for every chart type under `examples/gallery/` and `dev/build_gallery.py` to draw them. `build` takes the slug `dot-plot`. Three Vega-Lite recipes corrected (sparkline, density, error bars). |
| 1.7.0 | 2026-12-20 | `build --log-y` for a log y axis that names itself, and `--partial-from` to dash an unfinished last period. |
| 1.6.0 | 2026-12-05 | The skill's check step limits callouts to two per panel, placed so they do not collide. |
| 1.5.1 | 2026-11-29 | A `directory/` copy of the skills and knowledge base for the Claude plugin directory. Nothing changes for other installs. |
| 1.5.0 | 2026-11-21 | Ten more `lint` warnings; `lint` takes several specs or `--dashboard` and checks colours and chart types across panels; `data` reports blank strings, mixed types, bad dates, duplicate keys and default-looking values. |
| 1.4.0 | 2026-11-20 | Nine more `lint` warnings; `pick` cautions `precision-on-area` and `map-not-needed`; `build --source`, `--forecast-from` and `--highlight-latest`. Bars with unordered labels are sorted by value. |
| 1.3.0 | 2026-11-19 | `lint` warns on low-contrast marks, heavy fills and rainbow colour scales. |
| 1.2.0 | 2026-11-19 | `cw.py lint`: fails on bars or areas that do not start at zero, dates on an evenly spaced axis and a squared size scale, with a dozen style warnings. |
| 1.1.0 | 2026-11-17 | Three additions to the knowledge base from book notes, marked unverified. |
| 1.0.0 | 2026-11-09 | First stable release. No change in behaviour from 0.8.6; a breaking change now needs 2.0. |
| 0.8.6 | 2026-10-17 | Knowledge corrections: Mermaid's treemap and venn do not need Mermaid 12, so they stay in Markdown on GitHub and Obsidian; a colour-keyed dual axis is allowed when absolute levels matter. |
| 0.8.5 | 2026-10-05 | A root `plugin.json` so GitHub Copilot CLI and the awesome-copilot marketplace find the plugin. |
| 0.8.4 | 2026-10-03 | Rendering Mermaid through `npx` now runs `@mermaid-js/mermaid-cli@12.0.0` instead of whatever version npm served that day. README Privacy section. `plugin.json` links the wiki, issues and privacy notes for the Claude directory. |
| 0.8.3 | 2026-10-03 | Research refresh of the `chartwright` skill. The skill mentions Microsoft's Flint as an optional back end for people who already run it. No library changes affect charts. |
| 0.8.2 | 2026-09-26 | Both skill descriptions rewritten so agents can tell them apart, and shortened under the 1,024-character limit Copilot enforces. Trigger evals for `claude plugin eval`. |
| 0.8.1 | 2026-09-18 | `kb/INDEX.md` links every chart, target and rule, so the knowledge base reads as linked pages on GitHub and in Obsidian. No Release page. |
| 0.8.0 | 2026-09-18 | Each target records where it was tested; the skill asks before using an untested target; `cw.py tested`. |
| 0.7.0 | 2026-09-18 | Plotly and matplotlib build waterfall, dumbbell and bullet charts; dumbbells take a wide (`--y2`) or long layout. |
| 0.6.0 | 2026-09-18 | `--y2`. Vega-Lite builds bullet, range band, connected scatter and bump charts. |
| 0.5.0 | 2026-09-18 | Targets `plantuml`, `d2`, `observable-plot`, `gsheets` and `docx` (16 in all). `--json` and `--strict` accepted after the command. Mermaid bars get a zero-based axis. |
| 0.4.0 | 2026-09-18 | Targets `xlsx` and `gdocs`. |
| 0.3.0 | 2026-09-18 | Targets `echarts`, `pptx` and `quickchart`. The repository became public. |
| 0.2.0 | 2026-09-18 | `terminal` target; seven more Vega-Lite charts; `--flag namedSeries`. No Release page. |
| 0.1.1 | 2026-09-18 | `--agg`; the chooser matches chart names as whole words. No Release page. |
| 0.1.0 | 2026-09-18 | First version: both skills, the knowledge base, five targets and `cw.py`. No Release page. |

The 0.1.0 changelog entry is dated 2026-09-17, the day the work started; its tag is from the 18th. The 0.8.4 changelog entry says 2026-10-04, the date in UTC; the tag and commit are from the evening of 2026-10-03 in US Central time. For the same reason a Release page from 0.8.5 on can show the day after the date here. Every version from 0.8.5 to 1.7.0 has a tag and a Release page. 1.7.1 is on `master` with no tag or Release page yet.

## Updating

How you update depends on how you installed.

### Claude Code plugin

Refresh the marketplace, then update the plugin, and restart Claude Code. This went from 0.8.3 to 0.8.4 with Claude Code 2.1.281 on 2026-10-03, and was not run again for later versions:

<!-- outputs: skip (run by hand, not by the verify script) -->
```console
$ claude plugin marketplace update chartwright
Clone complete, validating marketplace…
✔ Successfully updated marketplace: chartwright
$ claude plugin update chartwright@chartwright
Checking for updates for plugin "chartwright@chartwright"…
✔ Plugin "chartwright" updated from 0.8.3 to 0.8.4 for scope user. Restart to apply changes.
```

To remove it:

<!-- outputs: skip (run by hand, not by the verify script) -->
```console
$ claude plugin uninstall chartwright@chartwright
✔ Successfully uninstalled plugin: chartwright (scope: user)
```

Inside Claude Code, `/plugin` opens the same choices.

### Copied folders

Replace all three folders, `skills/`, `kb/` and `scripts/`, with the ones from the new tag, as in [Getting started](Getting-Started#github-copilot-and-other-agents-copy-the-folders). Replacing only one of them can leave a skill that names a command or a chart the others lack. Notes and test records you added with `cw.py note` or `cw.py tested` are in `kb/`, so copy them across first, or better, send them as a pull request.

### gh skill

`gh skill update` compares each installed skill with the repository and downloads the new version. It updates the skill folders only, so replace `kb/` and `scripts/` from the same tag by hand. Not tested.

## Knowing which version you have

There is no `cw.py --version`. In Claude Code, `claude plugin list` shows the version. In a copy, the knowledge base's size gives a rough idea (`cw.py doctor` prints the chart and target counts), and a skill installed with `gh skill` records the ref in its `SKILL.md` frontmatter.
