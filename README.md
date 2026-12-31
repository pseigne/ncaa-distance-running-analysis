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

## Models

The models predict how much an athlete's 5k time improves per class year, in seconds, from their starting time, gender, division, school, and climate. How the athletes trained isn't in the data.

They use a different sample from the charts above: Division I and III, 5k only, December 2021 to March 2026. That is 43,929 performances, reduced to 7,058 athletes with times in more than one class year. The models use the 4,720 athletes with no missing values, who improve by 15.15 seconds per year on average (standard deviation 31.31). 80% were used for training and 20% for testing.

| Model | Test R² | Test MAE (s) | Test RMSE (s) |
| --- | --- | --- | --- |
| LASSO | 0.095 | 21.46 | 30.04 |
| Best subset (OLS) | 0.094 | 21.51 | 30.05 |
| Gradient boosting | 0.084 | 21.24 | 30.21 |
| Random forest | -0.065 | 23.37 | 32.58 |

<img src=".github/images/model-ranking.png" alt="Bar chart of test RMSE by model, lowest for LASSO and highest for random forest" width="700">

- **Overall:** the models predict poorly. The best explains about 9.5% of the variation in improvement, and random forest does worse than guessing the average.
- **Starting time:** the strongest predictor in every model. Slower starters improve more.
- **Division:** Division III athletes improve slightly less in the linear models.
- **School and climate:** enrollment, admissions, aid, cost, temperature, humidity, and elevation are not statistically significant in the best subset model.

Limits:

- The best subset size was chosen by its test error, so its score is slightly optimistic.
- Schools were matched to outside data by name, and some matches are wrong (Wright State was matched to Wichita State).
- The public/private column is 0 for every school, so the models don't test it.

## Notebooks

| Notebook | Purpose |
| --- | --- |
| `notebooks/scraping/scraper.ipynb` | Collects results from TFRRS |
| `notebooks/eda/tffrs_distance_eda.ipynb` | Participation, performance, and class-year trends |
| `notebooks/eda/tffrs_distance_individuals.ipynb` | Follows the same athletes over time |
| `notebooks/eda/seasonal_eda.ipynb` | Climate, elevation, and selectivity |
| `notebooks/modeling/tffrs_ML.ipynb` | Early join of school and weather features |
| `notebooks/modeling/01_data_processing.ipynb` | Collects 5k results, adds school and climate data, and calculates improvement |
| `notebooks/modeling/02_models.ipynb` | Trains and compares the four models |

Data is in `data/raw`, `data/interim`, and `data/processed`, in the order it was produced. The model data is `data/processed/data_clean.csv`, with athlete names replaced by numbers. The results table is `results/model_performance_summary.csv`.

Outside data for the models, not included here:

- [EADA](https://ope.ed.gov/athletics/) files for 2020-21 through 2023-24: enrollment, sector, and athletic aid
- [IPEDS](https://nces.ed.gov/ipeds/) `adm2024` and `drvcost2024`: admissions, SAT scores, and cost
- [Open-Meteo](https://open-meteo.com/): temperature, precipitation, humidity, and elevation

## Run it

```sh
pip install jupyterlab pandas numpy matplotlib seaborn requests beautifulsoup4 geopy statsmodels "scikit-learn<1.9" openpyxl
jupyter lab
```

`02_models.ipynb` runs from the repo as is and takes about 6 minutes. `01_data_processing.ipynb` needs the outside data above and is saved with its output.

The other notebooks load CSV files by name alone, so copy the file a notebook needs from `data/` next to it, or edit the path in its first cells.
