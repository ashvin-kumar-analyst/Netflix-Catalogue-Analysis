# Netflix catalogue analysis

Ashvin Kumar · Python and Jupyter

- **[Explore the full Python project](Ashvin_Kumar_Netflix.ipynb)** — title-level data cleaning, charts and recommendations. The saved results are visible online. To rerun this notebook, place `netflix_titles.csv` in the working directory.
- **[Compare release years and catalogue additions](analysis.ipynb)** — a shorter analysis with built-in summary counts. This notebook runs without the CSV.

**2018 was the most common release year, but Netflix added the most titles in 2019.** These figures answer different questions. A film released in 2018 and added to Netflix in 2019 appears in both counts. The [side-by-side charts](analysis.ipynb) show how the two timelines differ across the same six years.

This project examines a historical snapshot of **8,807 titles**. It looks at the mix of movies and TV shows, when titles joined the catalogue, and which genres, countries and ratings appear most often.

## What was in the catalogue?

| Format | Titles | Share of titles |
| :--- | ---: | ---: |
| Movies | 6,131 | 69.6% |
| TV shows | 2,676 | 30.4% |
| **Total** | **8,807** | **100.0%** |

There were **2.29 movies for every TV show**. Each series counts as one title, even when it has several seasons. To compare how much content viewers could actually watch, a catalogue planner would also need episode counts and runtimes.

## When did titles join Netflix?

Of the 8,797 titles with a recorded addition date, **5,544 (63.0%)** joined between 2018 and 2020.

| Year | Titles added | Change from previous year |
| :--- | ---: | ---: |
| 2017 | 1,188 | +759 |
| 2018 | 1,649 | +461 |
| 2019 | 2,016 | +367 |
| 2020 | 1,879 | −137 |

Additions fell **6.8%** from 2019 to 2020. This describes the titles present in the snapshot. The dataset does not track removals, so the change cannot tell us how much the active catalogue grew or shrank. The charts flag 2021 because it may cover only part of the year.

## What stands out in the metadata?

| Question | Finding | How to read it |
| :--- | :--- | :--- |
| Which genre label appears most often? | International Movies, 2,752 titles | A title can carry more than one genre label. |
| Which countries appear most often? | United States 3,689 · India 1,046 · United Kingdom 804 | A co-production counts towards each country listed. |
| Which content rating is most common? | TV-MA, 3,207 titles (36.4%) | This is an age classification, not a viewer review. |

### Why the denominator matters

India appears in the production credits for **1,046 titles**. That works out to **11.9%** of the full catalogue. Excluding the 831 titles with no recorded country gives **13.1%** of the 7,976 titles with known countries. The title count stays the same. Only the comparison group changes.

To investigate demand in India, the next step would be to compare viewing hours per available title and completion rates in that market. Country credits alone cannot answer that question.

## How the analysis works

1. **Check the records.** The title-level workflow removes exact duplicate rows, checks for unique IDs and normalises whitespace. It flags unexpected date formats before calculating annual counts.
2. **Keep the dates separate.** Group by `release_year` for releases and use `date_added` for catalogue additions. The 10 undated titles still count in the format breakdown.
3. **Count labels carefully.** Split country and genre fields, remove repeated labels within each title and rank the results. A title can appear in more than one category.
4. **Validate the results.** Check that movies and TV shows add up to all titles, and that dated plus undated records reconcile to the same total.

## Run the summary notebook

The [notebook](analysis.ipynb) includes saved outputs and the summary counts used to calculate the percentages and draw the charts. You can view the results online without installing anything.

To run locally, download the notebook, open a terminal in its folder and run:

```bash
python -m pip install notebook pandas numpy matplotlib seaborn
jupyter notebook analysis.ipynb
```

Choose **Run All**. The notebook prints the input it uses:

- **Included summary counts** — reproduces the published charts and calculations without a separate download. These counts do not contain individual title records.
- **Title-level CSV** — place `netflix_titles.csv` beside the notebook before running to calculate the tables from individual records. The CSV is not bundled. It needs `show_id`, `type`, `date_added`, `release_year`, `listed_in`, `country` and `rating`. Use dates such as `September 9, 2021`.

The written findings refer to the 8,807-title snapshot. A different CSV may produce different results.
