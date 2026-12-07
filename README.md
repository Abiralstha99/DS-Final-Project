# Understanding Earthquake Patterns in Nepal

This project explores recorded earthquake frequency, seasonal patterns, locations, magnitude, and depth in the Nepal area. It also examines activity around the 2015 Gorkha earthquake.

## Data

The raw earthquake catalog is in [data/raw/Earthquake.csv](data/raw/Earthquake.csv). The preprocessing notebook filters it to earthquakes within 26°22′–30°27′ N and 80°04′–88°12′ E and saves the result to [data/processed/cleaned.csv](data/processed/cleaned.csv). The rectangular area includes parts of India and China.

The cleaned dataset contains 1,422 earthquakes, from May 28, 1951 to November 11, 2026, with a minimum magnitude of 3.0. Its date and time fields use UTC. The project uses earthquake catalog data from the [USGS Earthquake Catalog](https://earthquake.usgs.gov/earthquakes/search/).

## Notebooks

Run the preprocessing notebook first to regenerate the cleaned dataset. The other notebooks can then be run independently.

| Notebook | Purpose |
| --- | --- |
| [Data preprocessing](notebooks/datapreprocessing.ipynb) | Inspect, filter, and save the earthquake data. |
| [Frequency and seasonality](notebooks/frequency_seasonality.ipynb) | Explore changes over time and monthly and seasonal patterns. |
| [Locations and the Gorkha earthquake](notebooks/locations_and_gorkha.ipynb) | Map earthquake locations and compare activity before and after the 2015 earthquake. |
| [Magnitude and depth](notebooks/magnitude%26Depth.ipynb) | Examine magnitude and depth distributions, their association, and unusual events. |

## Getting started

Install Python and the project dependencies from the repository root, then start Jupyter.

```sh
python -m pip install -r requirements.txt
jupyter notebook
```

Open a notebook in the `notebooks/` folder and run its cells in order. Figures are stored in `figures/`.
