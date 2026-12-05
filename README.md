# Minute to Win It

Of 23 players, 16 finished before the minute, one won at the buzzer, and six timed out. The notebooks explore the cost of the final win and why a phone-group comparison reverses when birth season is taken into account.

| Notebook | Question and result |
| --- | --- |
| [Racing the clock](notebooks/01_racing_the_clock.ipynb) | The last win took 77 additional player-seconds. A completion curve, restricted mean, and station-time model explain when a 49-second cutoff would outperform the full minute on wins per hour. |
| [When the phone gap reverses](notebooks/02_when_the_phone_gap_reverses.ipynb) | The Android-minus-iPhone elapsed-time gap changes from +2.36 seconds overall to −3.63 within seasons. Win-rate and speed contributions, 2,100 exact permutations, and a leave-one-out check explain the reversal and its limits. |

## Data

[The raw CSV](data/minute-to-win-it.csv) preserves the four headers and all 23 data rows from the **Sheet1** tab of *Minute to Win It*, including spelling, capitalization, and spacing. Names are retained in the private source CSV. Charts and statistical summaries omit them. The second notebook standardizes phone labels and maps the single “Summmer” entry to “Summer” in memory.

The scorekeeper recorded **59** for the one participant who finished at exactly 60 seconds and **60** for each timeout. Both notebooks derive elapsed seconds and a win flag from this rule. Time beyond 60 seconds is unobserved for the six timeouts.

## Run

From the repository root, run the following with Python 3.12.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open either notebook and choose **Run All Cells**. Each runs independently. JupyterLab displays the interactive Plotly figure. Static charts, tables, and Markdown conclusions are saved in the notebooks for GitHub preview.
