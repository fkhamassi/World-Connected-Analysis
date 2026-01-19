# World Connected Project

Explore how the world has become more connected over time by analyzing historical population trends alongside the growth of internet adoption. This repository contains a Jupyter notebook and curated datasets to visualize and compare trajectories by continent and worldwide.

## Repository Structure

- `world-connected-project.ipynb` — Main notebook with data loading, cleaning, and visualizations
- `historical-world-population.csv` — Historical world population dataset
- `world-internet-users.csv` — Internet users dataset (global + regions)
- `extension-historical-population-by-continent.csv` — Population data organized by continent (extended/processed)
- `extension-internet-users-by-continent.csv` — Internet users data organized by continent (extended/processed)
- `sources.txt` — Source citations and links for all datasets

## Goals

- Visualize long-term world population trends.
- Chart internet-user growth by continent and globally.
- Compare the pace of internet adoption against population growth.
- Produce clear, publication-ready figures to support storytelling about connectivity.

## Quickstart

### 1) Set up Python + Jupyter (Windows PowerShell)

```powershell
# Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\Activate.ps1

# Upgrade pip and install dependencies
pip install -U pip
pip install jupyter pandas matplotlib seaborn

# Launch Jupyter Lab or Notebook
jupyter lab
# or
jupyter notebook
```

### 2) Open and run the notebook

- Open `world-connected-project.ipynb`.
- Run all cells (Kernel → Restart & Run All) to re-generate figures.
- If any plots do not render, ensure the dependencies above are installed.

## Data Notes

This project relies on openly available data. See `sources.txt` for full citations and direct links. Key sources include:

- Population:
  - HYDE (2023); Gapminder (2022); UN WPP (2024) — aggregated and processed by Our World in Data.
  - OWID “Population” dataset: https://ourworldindata.org/grapher/population
- Internet users:
  - Our World in Data "Internet" entry: https://ourworldindata.org/internet
  - Statista: Number of internet users worldwide (2005–2024): https://www.statista.com/statistics/273018/number-of-internet-users-worldwide/

Please review data providers’ terms of use and cite accordingly when reusing figures or tables.

## Reproducibility

- All data files needed to run the notebook are included in this repo.
- The notebook stores some rendered outputs; re-run cells to reproduce them locally.
- For deterministic runs, consider pinning package versions in a `requirements.txt` or `pyproject.toml`.

## Potential Extensions

- Compute internet penetration rates (internet users / population) by continent over time.
- Add interactive plots (Plotly/Altair) and dashboards.
- Incorporate regional breakdowns beyond continents.
- Automate updates by pulling the latest OWID/Statista data.

## Contributing

Pull requests are welcome for:
- Data cleaning improvements and new derived metrics.
- Better visualizations (color schemes, accessibility, labeling).
- Documentation enhancements and reproducibility fixes.

## Acknowledgements

- Our World in Data, HYDE, Gapminder, United Nations, and Statista for making data accessible.
- The open-source Python ecosystem (Jupyter, Pandas, Matplotlib, Seaborn).

---

If you use this work, please provide attribution to the data sources listed above and link back to this repository.