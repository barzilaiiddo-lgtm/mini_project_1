# AI usage

## Setup

- Tool used: OpenAI Codex.
- Delegated tasks: Reviewed the assignment, proposed a work plan, and created the starter notebooks and project documentation.
- Example: Codex wrote the Q2 loading cell using a relative path and the supplied CSV's exact filename.
- Verification: Codex executed the loading cell from the project folder and compared the resulting dimensions with a separate read of the CSV.

## Q1A regular firing

- Codex implemented the agreed 100 ms interval and 50 ms start time using NumPy's `arange`.
- Codex ran the notebook's Python cells and checked the spike count, recording bounds, first and last spike times, and all intervals between adjacent spikes.

## Q1A irregular firing

- Codex chose independent exponential waiting times with a mean of 0.10 seconds and implemented the simulation. Seed 42 produced 60 spikes.
- Codex checked that repeating seed 42 reproduced the timestamps and that a zero-length recording returned no spikes. Across 1,000 seeds, every spike train stayed ordered and inside the five-second window, with an average of 50.031 spikes per recording.

## Q1A bursting firing

- Tool used: Claude Code (Claude Opus).
- Claude proposed three designs. I chose fixed bursts of five spikes 10 ms apart, with random quiet gaps between bursts. I then chose a quiet gap of 0.10 seconds plus an exponential wait averaging 0.36 seconds, over a uniform or normal gap. A normal gap can produce tiny or negative gaps that merge bursts. I also agreed that the recording starts with a quiet gap and that a burst crossing five seconds is cut off.
- Claude implemented `simulate_bursting` and ran the notebook from top to bottom. Seed 42 produced 35 spikes in seven complete bursts.
- Across 1,000 seeds, every spike train was ordered and inside the five-second window, and every burst except possibly the last had five spikes 10 ms apart. No quiet gap was shorter than 0.10 seconds, and 84 recordings ended with a partial burst. The average was 49.255 spikes per recording.
- Long simulations gave a mean quiet gap of 0.4602 seconds (expected 0.46) and a rate of 10.019 spikes per second (expected 10). Repeating a seed reproduced the timestamps, and a zero-length recording returned no spikes.

## Q1A refractory period

- Tool used: Claude Code (Claude Sonnet).
- I challenged the AI-built irregular model, which allowed arbitrarily short gaps, by suggesting a refractory period. This replaces the model and the results in the irregular firing section above.
- Claude measured that about 2% of the old model's gaps were under 2 ms, and about 60% of 5-second recordings had at least one. I asked whether 2 ms was scientifically accurate. Claude described it as a rounded value at the upper end of a commonly cited 1–2 ms absolute refractory period. This was from general knowledge and has not yet been checked against a source.
- Claude changed each gap to 0.002 seconds plus an exponential wait averaging 0.098 seconds, then ran the notebook's code cells in order. Seed 42 produced 60 spikes, with a shortest gap of 4.1 ms.
- Across 1,000 seeds, every spike train stayed ordered and inside the window, the shortest gap was 2.004 ms, and the average was 50.006 spikes per recording. A long simulation gave a mean gap of 0.0996 seconds (expected 0.10). Repeating a seed reproduced the timestamps, a zero-length recording returned no spikes, and invalid refractory values were rejected. The regular and bursting neurons have shortest gaps of 100 ms and 10 ms.

## Q1B raster plot

- Tool used: Claude Code (Claude Sonnet).
- Claude wrote the raster plot code, saved the figure to `figures/q1_raster.png`, and drafted the observations under it.
- Claude ran the notebook's code cells in order, confirmed that the plotted tick positions match all three spike-time arrays (50, 60 and 35 spikes), and inspected the saved image.

## Q1B ISI histograms

- Tool used: Claude Code (Claude Sonnet).
- I asked whether the instructions required adding a longer simulation. Claude had suggested it, then confirmed the assignment does not ask for it. I chose to use only the five-second recordings.
- Claude wrote the histogram code with shared logarithmic bins and saved `figures/q1_isi_histograms.png`.
- Claude ran the notebook's code cells in order, confirmed that every interval falls inside the bins (49, 59 and 34 intervals), and inspected the saved image.

## Q1B summary statistics

- Tool used: Claude Code (Claude Sonnet).
- Claude wrote the code and explanation for firing rate, mean, median and standard deviation of the intervals, and the coefficient of variation.
- Claude ran the notebook's code cells in order and checked the table against a separate calculation from the spike times using Python's `statistics` module.
- I drafted answers about firing rate, mean versus median ISI, and CV. Claude gave feedback. I pointed out that the contrast between the short within-burst gaps and the long between-burst gaps matters, not only the long gaps. At my request, Claude combined these into the written interpretation.

## Q1C validation checks

- Tool used: Claude Code (Claude Opus).
- Claude designed and wrote three checks: temporal behavior across 1,000 recordings, statistical properties from long simulations compared with values predicted from the parameters, and edge cases with reproducibility and invalid parameters.
- Claude ran the notebook's code cells in order and all checks passed.
- To confirm that the checks test the model and not only that the code runs, Claude ran them against seven deliberately broken versions of the models, run outside the notebook and then discarded. These versions ignored the refractory period, lengthened the mean interval, removed the minimum quiet gap, reversed the spike order, kept spikes after 5 s, ignored the seed, or used a 110 ms regular interval. Every broken version made a check fail.


## Q1D new realizations

- Tool used: Claude Code (Claude Opus).
- I asked whether my part B interpretations held across many recordings. Claude tested 1,000 recordings and found that some did not. My seed 42 results suggested the bursting neuron has a larger mean ISI and a lower firing rate than the irregular neuron, but across recordings this happened in only about 27% and 51% of cases. CV and the bursting median ISI were stable in every recording.
- Claude wrote the code for example realizations, statistics across 1,000 new seeds, the rate versus CV plot and the comparison table, and drafted the interpretation and final conclusion. The figures are saved as `figures/q1_realizations_raster.png` and `figures/q1_rate_vs_cv.png`.
- Claude ran all of the notebook's code cells in order, checked that every recording had enough spikes to calculate a CV, inspected both figures, and confirmed that the numbers in the text match the code output.

## Q2A step 1: data structure

- Tool used: Claude Code (Claude Sonnet).
- Claude proposed splitting the audit into four steps and asked me what a row represents, whether RAM is numerical or categorical, and what is limiting about `Memory` stored as text.
- I answered that a row is a specific laptop configuration. Claude tested this and found 48 rows, in 24 pairs, that match in every column except price, so the notebook describes a row as a listing of a configuration and its price.
- I argued that RAM is numerical rather than categorical or only ordinal, because each value is the actual amount of memory. Claude agreed.
- I suggested turning `Memory` into a number and possibly ignoring SSD versus HDD, while noting that SSD is better. Claude disagreed with dropping the type, since part B requires a `Storage type` column.
- Claude wrote the column summary table, the repeated-name and identical-specification checks, and the explanation under them.
- Claude ran the notebook's code cells in order and checked the row, name, identical-specification and unique-value counts with Python's `csv` module. It also found that some product names differ only in capital letters (for example `Macbook Air` and `MacBook Air`). This is left for the data quality step.

## Q2A step 2: missing values, duplicates and spellings

- Tool used: Claude Code (Claude Sonnet).
- I asked whether the differences in capital letters should be documented. Claude agreed, and suggested documenting them in part A and fixing them in part B.
- Claude proposed the checks and suggested keeping rows that differ only in price, and I approved the plan.
- Claude wrote the checks for empty values and text placeholders, the comparison that ignores capital letters and extra spaces, and the explanation under them.
- Claude ran the notebook's code cells in order and checked the empty-value, unique-value and duplicate counts with Python's `csv` module.

## Q2A step 3: units, ranges and prices

- Tool used: Claude Code (Claude Sonnet).
- Claude asked how I would treat a price of 0. I answered that it should count as missing, because a price of zero does not make sense.
- Claude proposed the checks, judged the ranges realistic from general knowledge (not checked against a source), and suggested keeping every row. I approved the plan.
- Claude wrote the code for the numerical ranges, the cheapest and most expensive laptops, and the contradictory `Full HD` labels, and wrote the conclusions.
- Claude ran the notebook's code cells in order and checked the ranges, zero or negative counts, extreme prices and the 5 contradictory labels with Python's `csv` and `statistics` modules.

## Q2A step 4: problems and decisions

- Tool used: Claude Code (Claude Sonnet).
- I asked why the problems are not fixed in part A. Claude explained that part A finds problems and decides which to address, and part B fixes and validates them.
- Claude proposed the decision for each problem and pointed out that keeping the rows that differ only in price gives those configurations more weight. I approved the plan.
- Claude wrote the decision table.
- I had added a note to the step 1 explanation about separating the number in `Memory` from the type. At my request, Claude rewrote that sentence.

## Independent review

As the analysis develops, document at least one specific AI-generated assumption, suggestion, or mistake that you challenged, modified, or independently verified. Include the check you performed and its result.
