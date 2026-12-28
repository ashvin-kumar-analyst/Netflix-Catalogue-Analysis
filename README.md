# Netflix catalogue analysis

[Explore the notebook and charts](analysis.ipynb) · Ashvin Kumar

How does the mix of movies and TV shows vary across the catalogue? This Python analysis examines 8,807 titles across 12 fields, including country, genre, release year and content rating.

## Catalogue mix

| Format | Titles | Share |
|---|---:|---:|
| Movies | 6,131 | 69.6% |
| TV shows | 2,676 | 30.4% |

Movies outnumber TV shows by about 2.3 to 1. The United States leads the country counts, and TV-MA is the most frequent rating. International Movies, Dramas and Comedies are among the most common genre labels.

## Interpretation

The catalogue shows what was available in this dataset. To assess audience demand, compare these counts with viewing hours and completion rates by format and market.

## Run locally

1. Install Jupyter and the Python libraries with `pip install notebook pandas numpy matplotlib seaborn`.
2. Place the original `netflix_titles.csv` beside the notebook. The CSV is not bundled.
3. Launch `jupyter notebook`, open `analysis.ipynb` and run the cells in order.

## Credit

Ashvin Kumar adapted this notebook from a GitHub project. The supplied notebook does not identify the original repository.
