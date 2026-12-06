Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `cw.py` starts.** The Python is older than 3.9. Install a newer one.
- **`No such file or directory` for `cw.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## Renderers

- **`vl_convert missing: pip install vl-convert-python`.** Install the package with the same `python` that runs `cw.py` ([renderer packages](Install-Python#optional-the-renderer-packages)). The same goes for `No module named 'matplotlib'`, `'pptx'`, `'openpyxl'` or `'docx'`.
- **`no mmdc and no npx`.** Node is missing. See [Install Node.js](Install-Node), or leave the Mermaid block as text for the Markdown host to draw.
- **`npx` hangs the first time.** It is downloading the Mermaid CLI and a headless browser, about a few hundred megabytes. Later runs reuse them.
