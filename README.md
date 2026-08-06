# ECON7110 — Elasticity Worksheet

Optional enrichment for Lecture 2 (The Supply and Demand Model). One notebook,
about 30 minutes, no Python knowledge assumed. Runs entirely in the browser via
JupyterLite — students need a link and nothing else.

## What's in the worksheet

This is built around the relation between the slope of a demand curve and 
the price elasticity of demand.

| Section | Point being made |
|---|---|
| 1 | Same curve, both axis conventions. Larger `b` is steeper in one panel, flatter in the other. |
| 2 | `ε = -bP/Q`. One straight line has one slope but every elasticity. At a shared point, steeper (in the maths view) means more elastic. Constant-elasticity demand closes it off. |
| 3 | Two parallel curves: "which is more elastic" has no answer until you say *compared at the same fare, or the same quantity* — the ranking reverses. Answer hidden behind a click. |
| 4 | Resolves the open question on Lecture 2 slide 14. The airline started at `ε = -1` exactly, i.e. the revenue peak, so adding the flight had to lose money. Reproduces the slide's $8,000k → $7,875k. |
| 5 | Capstone: students are handed a randomised route, fit demand, use `ε` to decide whether to raise or cut the fare, then see the truth. Closes on why the fitted line is only a demand curve if demand held still (slide 21). |



## Files

```
content/elasticity-worksheet.ipynb   the worksheet
requirements.txt                     pinned build dependencies
jupyter_lite_config.json             JupyterLite build config
.github/workflows/deploy.yml         build + publish to GitHub Pages
```

The notebook is self-contained: all plotting code sits in one collapsed cell at
the top marked *"you can safely ignore this cell"*, so every cell a student sees
is three or four readable lines.
