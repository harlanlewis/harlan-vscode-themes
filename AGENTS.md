# AGENTS.md

A theme pack for VS Code and Cursor, derived from harlanlewis.com. `README.md` describes each theme and the design rules behind it.

## How the themes are made

The theme files under `themes/` are generated, along with the theme list in `package.json`. Change a palette or the shared structure in `build/generate.py`, then run `python3 build/generate.py`. A hand edit to a generated file is lost the next time it runs. `generate.py` uses only Python's standard library and is a dev tool, never a runtime dependency.

`./install.sh` links this checkout into every editor it finds, so a regenerated theme shows up on the next window reload.

## What the themes hold to

Hierarchy comes from weight and space more than colour, from one restrained palette of intent accents shared by every theme. Legibility beats fidelity: a monochrome theme still shows an error as an error. Palettes are the site's own tokens, so a colour that drifts from the site is a bug, not a variation.
