# Mini-Project 1 | From Data Generation to Scientific Analysis

Q1 simulates and compares neural spike patterns. Q2 explores laptop listings and their prices in euros.

## Contents

| File | Description |
|---|---|
| `Q1_neural_spikes.ipynb` | Simulates regular, irregular and bursting neurons over five seconds, compares them with raster plots, inter-spike interval histograms and summary statistics, validates the models with three checks, and compares 1,000 new realizations. |
| `Q2_laptop_analysis.ipynb` | Audits and cleans the laptop dataset, investigates three questions (RAM and price, characteristics related to price, best-value laptops for students and gamers), examines unusual prices, and ends with a short analytical report. |
| `laptop_price_dataset .csv` | The Q2 dataset. The filename includes a space before `.csv`. |
| `figures/` | Figures saved by the notebooks (`q1_*.png` and `q2_*.png`). |
| `AI_USAGE.md` | Which AI tools were used, for what, how the results were verified, and where AI suggestions were challenged. |
| `requirements.txt` | Python packages needed to run the notebooks. |

## Run the notebooks

From the project folder, create a Python environment, install the dependencies, and launch JupyterLab.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

On macOS or Linux, use `.venv/bin/python` instead of `.\.venv\Scripts\python.exe`.

Open either notebook and use **Run → Run All Cells**. Each notebook runs from top to bottom without other files, apart from the CSV for Q2, and saves its figures to `figures/`. Random simulations use fixed seeds, so the results are reproducible.

Both notebooks were run from top to bottom in a new environment with Python 3.12, using the newest versions of the packages (pandas 3.1, NumPy 2.5, Matplotlib 3.11) and the oldest versions allowed in `requirements.txt` (pandas 2.2, NumPy 2.2, Matplotlib 3.8). Both gave identical results.
