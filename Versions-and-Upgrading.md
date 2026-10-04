chartwright's version is the `version` in `.claude-plugin/plugin.json`. Each version has a git tag (`v0.8.4`), and from 0.3.0 on most have a GitHub Release. The skills and the knowledge base keep their own detailed changelogs in `skills/*/CHANGELOG.md`; the root [CHANGELOG](https://github.com/m4bwav/chartwright/blob/master/CHANGELOG.md) has a paragraph per version.

## Every version

Dates are the tag dates. The changelog lists no change that breaks an earlier command line.

| Version | Date | What changed for users |
|---|---|---|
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

The 0.1.0 changelog entry is dated 2026-09-17, the day the work started; its tag is from the 18th. The 0.8.4 changelog entry says 2026-10-04, the date in UTC; the tag and commit are from the evening of 2026-10-03 in US Central time.

## Updating

How you update depends on how you installed.

### Claude Code plugin

Refresh the marketplace, then update the plugin, and restart Claude Code. This went from 0.8.3 to 0.8.4 with Claude Code 2.1.281 on 2026-10-03:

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
