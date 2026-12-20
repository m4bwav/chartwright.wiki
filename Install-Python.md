You need **Python 3.9 or later** to use chartwright. Its script, `cw.py`, is plain Python with no other packages; the agent runs it to pick a chart for the data and build it for the target you name.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
python --version
```

On macOS and Linux, try `python3 --version` too. If it prints `Python 3.9` or any later version, skip to [Getting started](Getting-Started). If it prints an older version, or an error such as `'python' is not recognized` or `command not found`, install it below.

## Windows

1. Go to the official download page, <https://www.python.org/downloads/windows/>, and click the newest "Windows installer (64-bit)".
2. Run the downloaded file. On the first screen, tick **Add python.exe to PATH** at the bottom, then click **Install Now**.
3. When it says "Setup was successful", click **Close**.
4. Close the terminal and open a new one, so it sees the new PATH.

If you prefer the command line, Windows 10 and 11 ship with winget, Microsoft's package manager, which installs the same python.org build:

```sh
winget install --id Python.Python.3.14 --exact
```

## macOS

Not tested on macOS; written from the official guide at <https://docs.python.org/3/using/mac.html>, read 2026-12-06.

1. Go to <https://www.python.org/downloads/macos/> and download the newest "macOS 64-bit universal2 installer".
2. Open the `.pkg` file and click through the installer.
3. Open a new Terminal window and use `python3` (macOS has no plain `python` command).

## Linux

These steps are for Debian and Ubuntu.

Most Ubuntu and Debian installs already have Python 3. If not:

```sh
sudo apt update
sudo apt install python3 python3-pip
```

Use `python3` where this wiki writes `python`. Other distributions: not tested; use your package manager's `python3` package.

## Check the install

```sh
python --version
```

<!-- outputs: skip (run by hand on 2026-12-06, not by the verify script) -->
```text
Python 3.14.6
```

That is from Windows 11 on 2026-12-06; Ubuntu 26.04 printed `Python 3.14.4` for `python3 --version`. Any 3.9 or later works.

## Optional: the renderer packages

The text targets (Mermaid, web pages, QuickChart, PlantUML, D2, terminal) need nothing more. Pictures and office files each need a package, and only for their own target ([Render targets](Render-Targets)):

```sh
python -m pip install vl-convert-python matplotlib python-pptx openpyxl python-docx
```

| Package | For |
|---|---|
| `vl-convert-python` | Vega-Lite to PNG, SVG or PDF, and pictures for Word |
| `matplotlib` | static PNG and SVG charts |
| `python-pptx` | editable PowerPoint charts |
| `openpyxl` | editable Excel charts |
| `python-docx` | Word documents |

On this PC on 2026-12-06 pip installed vl-convert-python 1.9.0, matplotlib 3.11.2, python-pptx 1.0.2, openpyxl 3.1.5 and python-docx 1.2.0. If a package is missing, `cw.py render` says which one, for example `vl_convert missing: pip install vl-convert-python`.

## If something goes wrong

- `'python' is not recognized` (Windows) means Python is not on the PATH. Run the installer again, choose **Modify**, then **Next**, and tick **Add Python to environment variables**. Open a new terminal.
- Typing `python` opens the Microsoft Store: that is a Windows shortcut, not Python. Install from python.org as above, or turn the shortcut off in Settings, Apps, Advanced app settings, App execution aliases.
- More in [Troubleshooting](Troubleshooting).
