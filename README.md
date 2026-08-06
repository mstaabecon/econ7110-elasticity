# ECON7110 — Elasticity Worksheet

Optional enrichment for Lecture 2 (The Supply and Demand Model). One notebook,
about 30 minutes, no Python knowledge assumed. Runs entirely in the browser via
JupyterLite — students need a link and nothing else.

## Deploying it

1. Create a new **public** GitHub repo and push the contents of this folder to `main`.
2. In the repo, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push. The workflow builds the site and publishes it.
4. The worksheet lands at:

   ```
   https://<your-username>.github.io/<repo-name>/lab/index.html?path=elasticity-worksheet.ipynb
   ```

   That's the URL to give students. It opens the notebook directly rather than
   dropping them at a file browser.

To update the worksheet, edit `content/elasticity-worksheet.ipynb` and push;
the workflow redeploys automatically.

## Two things to check on the first deploy

Both are cheap to fix, and both are the reason to deploy once before the week
it's needed.

**1. Slider responsiveness.** Every slider is set to `continuous_update=False`,
so a redraw only fires when the student releases the handle rather than on every
pixel of the drag. This was done specifically because Pyodide redraws are slower
than a local kernel. If Section 1 (the twin-panel plot, the heaviest figure)
still feels sluggish on a mid-range laptop, the next step is to update the line
data in place rather than rebuilding the figure.

**2. First load time.** Pyodide downloads a Python runtime on first visit —
typically 10–20 seconds, then cached. Worth warning students in the announcement
so nobody assumes it's broken and closes the tab.

The notebook deliberately uses only `numpy`, `matplotlib`, `ipywidgets` and
`np.polyfit`, all of which ship in the base Pyodide environment. No `statsmodels`,
no extra wheels to fetch. Please keep it that way if you extend it — adding a
package that isn't in base Pyodide is the most likely way to break the build.

## What's in the worksheet

The whole thing is built around one confusion: elasticity looks like it should be
the slope of the demand curve, and it isn't.

| Section | Point being made |
|---|---|
| 1 | Same curve, both axis conventions. Bigger `b` is steeper in one panel, flatter in the other. |
| 2 | `ε = -bP/Q`. One straight line has one slope but every elasticity. At a shared point, steeper (in the maths view) means more elastic. Constant-elasticity demand closes it off. |
| 3 | Two parallel curves: "which is more elastic" has no answer until you say *compared at the same fare, or the same quantity* — the ranking reverses. Answer hidden behind a click. |
| 4 | Resolves the open question on Lecture 2 slide 14. The airline started at `ε = -1` exactly, i.e. the revenue peak, so adding the flight had to lose money. Reproduces the slide's $8,000k → $7,875k. |
| 5 | Capstone: students are handed a randomised route, fit demand, use `ε` to decide whether to raise or cut the fare, then see the truth. Closes on why the fitted line is only a demand curve if demand held still (slide 21). |

## Notes for the tutorial

- **Section 3 is the one students argue about.** The reveal explains the
  reversal, but it's worth five minutes in person — the instinct that a curve
  *has* an elasticity is stubborn.
- **Everyone's Section 5 answer differs.** The route, the true parameters, and
  which side of `ε = -1` they start on are all derived from a number the student
  types in. Roughly half will be told to raise the fare and half to cut it, so
  "what did you get" is a productive question rather than a shortcut.
- Section 4's revenue-maximising fare ignores costs, and Section 5 says so
  explicitly. If someone asks why the answer isn't marginal-cost-based, that's a
  good sign, and the honest answer is "later in the course".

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
