# NCAA Distance Running Analysis

Does where you go to school affect how much you improve as a distance runner? This project collects NCAA Division I distance results from [TFRRS](https://www.tfrrs.org/), joins them with climate, elevation, and admissions data for each school, and looks for patterns.

<img src=".github/images/performance-by-event.png" alt="Box plot of performance by event and gender" width="700">

## Data

- **76,278 performances** from late 2021 through 2025, indoor and outdoor, in the 1500m, mile, 3k, 5k, and 10k
- **36,769 best marks** by event and class year, following 7,265 athletes at 360 schools
- Seasonal temperature, elevation, and admissions selectivity by school, where available

## What the data shows

- **Temperature:** almost no relationship with yearly improvement. The strongest correlation is +0.024, for winter temperature.
- **Elevation:** times are slightly faster at higher schools. Few schools are at altitude and several of them are distance powerhouses, so this doesn't show that altitude is the cause.
- **Selectivity:** no clear difference in improvement between more and less selective schools.
- **Class year:** median times get slower from freshman to senior year. This is selection bias: older athletes run more of the longer events.

<img src=".github/images/elevation-3k.png" alt="3k times plotted against school elevation, men and women" width="700">

<img src=".github/images/spring-temperature-5k.png" alt="Average 5k time by school plotted against average spring temperature" width="560">

These are exploratory results: correlations and trend lines, not a causal analysis.

## Notebooks

| Notebook | Purpose |
| --- | --- |
| `notebooks/scraping/scraper.ipynb` | Collects results from TFRRS |
| `notebooks/eda/tffrs_distance_eda.ipynb` | Participation, performance, and class-year trends |
| `notebooks/eda/tffrs_distance_individuals.ipynb` | Follows the same athletes over time |
| `notebooks/eda/seasonal_eda.ipynb` | Climate, elevation, and selectivity |
| `notebooks/modeling/tffrs_ML.ipynb` | Joins school and weather features for a future model; no model is trained yet |

Data is in `data/raw`, `data/interim`, and `data/processed`, in the order it was produced.

## Run it

```sh
pip install jupyterlab pandas numpy matplotlib seaborn requests beautifulsoup4 geopy
jupyter lab
```

The notebooks load CSV files by name alone, so copy the file a notebook needs from `data/` next to it, or edit the path in its first cells.
