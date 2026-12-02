# AI usage

## Setup

- Tools used: OpenAI Codex (initial setup and early Q1) and Claude Code (later work, noted in each section).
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

## Q2B step 1: capital letters

- Tool used: Claude Code (Claude Sonnet).
- Claude proposed using the most common spelling, with the first one in the file for ties, instead of lowercasing everything. I approved the plan.
- Claude wrote the cleaning code, which changes a copy of the data, the checks and the explanation.
- Claude ran the notebook's code cells in order. `Product` went from 618 to 576 values (77 rows changed) and `CPU_Type` from 93 to 91 (3 rows changed). Only capital letters changed, and the row count stayed 1,275.
- Claude rebuilt the spelling choice separately with Python's `csv` module. It matched the notebook for every row, and the other columns were unchanged.

## Q2B step 2: operating-system names

- Tool used: Claude Code (Claude Sonnet).
- Claude proposed merging only `Mac OS X` and `macOS`, and keeping the three Windows entries separate. It pointed out that this could look inconsistent, since `Mac OS X` also covers older versions. I agreed to keep Windows separate.
- The explanation that Apple renamed Mac OS X to macOS comes from Claude's general knowledge and has not been checked against a source.
- Claude wrote the mapping, the checks and the explanation.
- Claude ran the notebook's code cells in order. The categories went from 9 to 8, 8 rows changed, `macOS` had 21 rows (all Apple), no value was empty and the row count stayed 1,275.
- Claude rebuilt the mapping separately with Python's `csv` module. It matched the notebook for every row.

## Q2B step 3: storage type

- Tool used: Claude Code (Claude Sonnet).
- Claude proposed writing two drives of the same type once, and keeping `Flash Storage` separate from `SSD`, with the trade-offs of each. I accepted both suggestions.
- Claude wrote the function that creates `Storage type`, the checks and the explanation, and updated the part A note about `1TB` and `1.0TB`.
- Claude ran the notebook's code cells in order. All 1,483 listed drives contained exactly one type word, no row was left without a type, and the row count stayed 1,275.
- Claude rebuilt the column separately with Python's `csv` and `re` modules. It matched the notebook for every row.

## Q2C choosing the questions

- Tools used: Claude Code (Claude Sonnet, then Claude Opus).
- Claude suggested three questions (RAM and price, price by storage type, price distribution by laptop type). I chose not to look at them and wrote my own: which laptop is the best value for two kinds of user (students who want a light laptop, and users who game or run local models and need RAM and a good GPU), which component affects price the most, and how RAM affects price.
- Claude challenged my questions. "Best value" needed a definition. The data has no battery life, benchmarks or graphics memory. "Affects" implies cause, and components tend to come together in the same laptops.
- After Claude pointed out that the data has no graphics memory, which matters for local models, I dropped local models, so the second user group is gamers only.
- I accepted rewording my other two questions as "which characteristics are most strongly related to price?" and "how is RAM related to price, and does that hold within the same laptop type?"
- I set first definitions. Students: at most 1.5 kg, at least 8 GB RAM and at least 512 GB SSD, cheapest first, with no budget limit. Gamers: the GPU matters more than RAM.
- I then asked whether "best value" could be a value equation instead of fixed limits. Claude proposed a weighted score from each laptop's rank: students ⅓ lightness, ⅓ storage and ⅓ low price, keeping at least 8 GB RAM and at most 1.5 kg; gamers ½ GPU, ¼ RAM and ¼ low price. I accepted the weights and the minimums.
- I rejected two of Claude's suggestions. Storage counts hard drives as well as SSDs, not SSD space only. Gamers are not limited to Nvidia GTX 10-series cards. Claude objected that ranking all 106 graphics card names would mostly be guesswork, and I agreed to a middle option: all Nvidia GTX cards, grouped into approximate performance levels from Claude's general knowledge (not checked against a benchmark source). AMD and other cards are left out.

## Q2C question 1: RAM and price

- Tool used: Claude Code (Claude Opus).
- Claude proposed the method (median price per RAM level, Spearman correlation overall and within each laptop type, and a two-panel figure). I approved it.
- SciPy is not installed, so Claude calculated Spearman as the Pearson correlation of the ranks, without adding a package.
- Claude wrote the code and the method explanation, and saved `figures/q2_ram_price.png`.
- Claude ran the notebook's code cells in order, recalculated every Spearman value with a separate pure-Python ranking (all matched: 0.76 overall, 0.48 to 0.85 by type), and inspected the saved figure.
- Interpretation: I pointed out that laptops with more RAM also have better components, so RAM may not be the main reason for the price, and asked Claude to check this with question 2. I suggested that gaming laptops are more expensive. Claude checked: gaming laptops cost more than notebooks and 2-in-1s, but about the same as ultrabooks and less than workstations. Claude drafted the interpretation, including my two points and an explanation of the dip at 12 GB, which I had not understood.

## Q2C question 2: characteristics related to price

- Tool used: Claude Code (Claude Opus).
- Claude chose the method (share of price differences explained by each characteristic's group averages) and grouped processor names into families, so that groups with many names do not look unfairly strong.
- Claude wrote the code and saved `figures/q2_price_factors.png`. As a check, it recalculated the score with randomly shuffled prices (all below 1.5%) and recalculated four scores separately with Python's `csv` module (all matched).
- Following my point about components going together, Claude added the RAM and price correlation within each processor family. It is weaker than overall (0.10 to 0.66, against 0.76).
- At my request, Claude drafted the interpretation.

## Q2C question 3: best-value laptops

- Tool used: Claude Code (Claude Opus).
- The users, weights and minimums are the ones I chose (see "Q2C choosing the questions"). Claude proposed scoring each feature by its rank within the user's group and the six graphics card levels. The levels come from Claude's general knowledge of Nvidia model numbers and have not been checked against benchmarks.
- Claude wrote the code for total and SSD storage, graphics card levels, value scores, the weight checks and the figure `figures/q2_value_scores.png`.
- Data problems Claude found and handled: one card name stores the letter M as the text `<U+039C>`, and one `GeForce 960M` lacks "GTX" in its name, so it is left out.
- Claude ran the notebook's code cells in order. Every one of the 237 GTX laptops received a level, and the SSD space never exceeded the total. Claude recalculated the student scores without pandas, and the top five matched.
- Changing the weights left 3–4 of the student top five in place, but only 1 of the gamer top five when price counted double, so the gamer ranking depends strongly on the weights.
- Claude offered to keep the gamer weights or change them, noting that a 5,499 euro laptop ranked as good value, and recommended keeping them. I chose to keep them. My reason, which is my own input: in the scientific method it is important not to change the analysis after seeing the results, because that skews the statistics. Claude supplied the term I could not remember, p-hacking (post hoc tuning).
- At my request, Claude drafted the interpretation, including my reason.

## Q2D unusual observations

- Tool used: Claude Code (Claude Opus).
- Claude proposed the IQR rule, applied to all laptops and within each RAM level (levels with at least 5 laptops), keeping flagged laptops and comparing results with and without them. I approved the plan.
- Claude wrote the code, the comparison table and the figure `figures/q2_outliers.png`.
- Claude ran the notebook's code cells in order. The rule flagged 28 laptops among all laptops (all expensive, mostly gaming and workstation) and 29 within their RAM level, 7 of them both. With the logarithm of the price, only 1 laptop was flagged, which shows that the prices are skewed to the right. Claude inspected the saved figure.
- At my request, Claude drafted the interpretation. Claude checked the comparison prices for the suspicious 1,279 euro Asus against the other Asus G701 laptops in the data. Neither suspicious price could be checked against an outside source, so both laptops were kept.

## Q2E analytical report

- Tool used: Claude Code (Claude Opus).
- At my request, Claude drafted the whole report, including the advice for a buyer, from the results of parts A to D. Claude checked that the numbers in the report match the notebook output.

## Final check before submission

- Tool used: Claude Code (Claude Opus).
- I asked Claude to check the whole project for anything that could lower the grade.
- Claude created a new Python environment outside the project, installed only `requirements.txt`, and ran both notebooks from top to bottom. Both ran without errors or warnings, and every printed result matched the outputs saved in the notebooks. Claude repeated this with older versions of pandas (2.2), NumPy (2.2) and Matplotlib (3.8), with identical results, and set these as minimum versions in `requirements.txt`, because Q2 uses a pandas option that older versions lack.
- Claude replaced leftover planning notes at the start of each part with short descriptions, updated the part A decision table to say that storage capacity is extracted in C3, and rewrote `README.md` to describe the contents and how to run the notebooks.

## Independent review

Examples of times I challenged, changed or added to the AI's work. The checks were run or explained by the AI at my prompting.

1. **Refractory period (Q1A).** I suggested adding one to the AI-built irregular model, which allowed arbitrarily short gaps, and asked whether 2 ms was scientifically accurate. Check: about 2% of the old model's gaps were under 2 ms, and about 60% of 5-second recordings had at least one. Result: the model was changed, and across 1,000 seeds the shortest gap was 2.004 ms. The 2 ms value has not been checked against a source.
2. **Longer simulation (Q1B).** Claude had suggested adding one. I asked whether the instructions required it. Claude confirmed they did not, and I kept only the five-second recordings.
3. **What explains the bursting statistics (Q1B).** I pointed out that the contrast between short within-burst gaps and long between-burst gaps matters, not only the long gaps. Claude agreed, and the interpretation was rewritten to say so.
4. **Whether my interpretations held in general (Q1D).** I asked whether conclusions drawn from seed 42 held across many recordings. Check: 1,000 recordings. Result: some did not. The bursting neuron had a larger mean ISI than the irregular neuron in only about 27% of cases, while its higher CV held in all of them.
5. **CV as evidence of bursting (Q1D).** I questioned the claim that a high CV alone does not prove bursting, since the bursting CV is usually higher. Claude explained that bursting giving a high CV does not mean a high CV implies bursting, using a made-up neuron that fires fast and then slowly (CV about 2.1, without repeated bursts). The claim stayed.
6. **RAM as a variable (Q2A).** I argued that RAM is numerical, not categorical or only ordinal, because each value is an actual amount of memory. The notebook treats it as numerical for that reason.
7. **Completeness of the audit (Q2A).** I asked whether capital-letter differences should be documented and whether every part A question had been answered. Result: the capital-letter problem was documented, and a checklist showed that missing values and duplicates, plausibility, and the decision list were still not in the notebook. They were then added.
8. **Choosing my own part C questions (Q2C).** Instead of using Claude's three suggested questions, I wrote my own, then set the definitions of "best value" and the priority of GPU over RAM. See the Q2C section above.
9. **Closing the notebook before edits (workflow).** I challenged Claude's repeated instruction to close the notebook tab, since edits had worked with it open. Claude agreed that closing is not required, and that the real risk is unsaved changes in the open tab.
