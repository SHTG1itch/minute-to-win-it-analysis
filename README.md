# Minute to Win It

A class game produced 23 recorded times, with six entries at exactly 60 seconds. Two executed Python notebooks explore what the deadline hides and why the apparent phone-group difference changes direction.

| Notebook | Question and result |
| --- | --- |
| [Racing the clock](notebooks/01_racing_the_clock.ipynb) | Why does averaging only sub-minute finishes lower the mean by 7.08 seconds? An interactive completion curve and a staircase-area calculation explain the difference. |
| [When the phone gap reverses](notebooks/02_when_the_phone_gap_reverses.ipynb) | Why does the Android-minus-iPhone gap move from +2.42 to −3.56 seconds? A within-season decomposition and all 2,100 season-preserving label assignments show what drives the change. |

## Data

[The raw CSV](data/minute-to-win-it.csv) preserves the four headers and all 23 data rows from the **Sheet1** tab of *Minute to Win It*, including spelling, capitalization, and spacing. Names are retained in the private source CSV. Charts and statistical summaries omit them. The second notebook standardizes phone labels and maps the single “Summmer” entry to “Summer” in memory.

The game title and maximum recorded time suggest seconds. The sheet has no timeout indicator. Both notebooks distinguish recorded times from eventual completion times.

## Run

From the repository root, run the following with Python 3.12.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open either notebook and choose **Run All Cells**. Each runs independently. JupyterLab displays the interactive Plotly figure. Static charts, tables, and Markdown conclusions are saved in the notebooks for GitHub preview.
