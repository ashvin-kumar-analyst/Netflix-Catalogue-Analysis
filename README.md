# Netflix catalogue analysis

Ashvin Kumar · Python and Jupyter

**[Open the analysis notebook](Ashvin_Kumar_Netflix.ipynb)** · [Download the dataset on Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

**2018 was the most common release year, but Netflix added the most titles in 2019.** These figures answer different questions. A film released in 2018 and added to Netflix in 2019 appears in both counts. The [notebook](Ashvin_Kumar_Netflix.ipynb) examines release years and catalogue additions separately.

This project examines a historical snapshot of **8,807 titles**. It looks at the mix of movies and TV shows, when titles joined the catalogue, and which genres, countries and ratings appear most often.

## What was in the catalogue?

| Format | Titles | Share of titles |
| :--- | ---: | ---: |
| Movies | 6,131 | 69.6% |
| TV shows | 2,676 | 30.4% |
| **Total** | **8,807** | **100.0%** |

There were **2.29 movies for every TV show**. Each series counts as one title, even when it has several seasons. To compare how much content viewers could actually watch, a catalogue planner would also need episode counts and runtimes.

## When did titles join Netflix?

Of the **8,797 titles with a valid addition date**, 5,544 (63.0%) joined between 2018 and 2020. July had the most additions across all years (827), followed by December (813).

| Year | Titles added | Change from previous year |
| :--- | ---: | ---: |
| 2017 | 1,188 | +759 |
| 2018 | 1,649 | +461 |
| 2019 | 2,016 | +367 |
| 2020 | 1,879 | −137 |

Additions fell **6.8%** from 2019 to 2020. This describes the titles present in the snapshot. The dataset does not track removals, so the change cannot tell us how much the active catalogue grew or shrank. The last recorded date is 25 September 2021, so 2021 is a partial year.

### How 88 dates were recovered

The CSV contains 8,807 titles. Ten have no addition date, and 88 TV shows have a space before the month name. With a strict date format, the parser reads **8,709** dates before trimming and **8,797** afterwards. For example, July rises from 819 to 827 additions after trimming. The notebook checks the difference month by month.

All date charts and trend summaries use the cleaned dates. The ten undated titles still count in the overall breakdown of movies and TV shows.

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

1. **Prepare the data.** Check missing values and duplicates, trim text fields and convert `date_added` to a date. Keep undated titles in the format breakdown.
2. **Compare timelines.** Group titles by release year and separately by the year and month they joined Netflix.
3. **Count labels.** Split genre and country lists into individual entries before counting them. A co-production can appear under multiple countries.
4. **Visualise the results.** Use pandas, NumPy, Matplotlib and Seaborn to explore title formats, ratings, running times and catalogue trends.

## Run the notebook

[Open Ashvin_Kumar_Netflix.ipynb](Ashvin_Kumar_Netflix.ipynb) to view the saved charts and results online.

1. Download [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) from Kaggle. The results here use the September 2021 snapshot with 8,807 rows and 12 columns.
2. Extract `netflix_titles.csv` from the ZIP and save it beside `Ashvin_Kumar_Netflix.ipynb`. The CSV is not bundled in this repository.
3. Open a terminal in that folder and run:

```bash
python -m pip install notebook pandas numpy matplotlib seaborn
jupyter notebook Ashvin_Kumar_Netflix.ipynb
```

Select **Run All** to execute the cells in order. The written findings refer to the 8,807-title snapshot. Results may differ with another CSV.
