# Netflix Titles: Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-analysis-150458?logo=pandas&logoColor=white)

An analysis of the Netflix catalogue: **8,807 movies and TV shows** added up to September 2021. It looks at what kind of content Netflix holds, where it comes from, how fast the catalogue grew, and how long titles are.

**Notebook:** [`notebooks/netflix_titles_analysis.ipynb`](notebooks/netflix_titles_analysis.ipynb)

## Key findings

| | |
|---|---|
| Movies / TV shows | **6,131 (70%) / 2,676 (30%)** |
| Top producing countries | United States (3,689), India (1,046), United Kingdom (804) |
| Biggest genres | International Movies (2,752), Dramas (2,427) |
| Most common rating | TV-MA, mature audiences (3,207 titles) |
| Median movie length | **98 minutes** (middle half: 87–114) |
| TV shows with only one season | **67%** |

**1. The catalogue grew fast after 2015.** Yearly additions went from under 100 titles in 2015 to a peak of **2,016 in 2019**. **55%** of titles arrived on Netflix within a year of their release, and 71% were released in 2015 or later.

![Titles added per year](figures/01_titles_added_per_year.png)

**2. US-made content dominates, but the catalogue is international.** The United States appears on more titles than the next five countries combined, yet "International Movies" is the single most common genre.

![Countries](figures/02_top_countries.png)

**3. Most shows end after one season**, and movies cluster tightly around 1.5–2 hours.

![Movie length and seasons](figures/04_movie_length_and_seasons.png)

## Method

1. **Data-quality checks:** required columns, duplicates and missing values. Director (30%), country (9%) and cast (9%) have the most gaps.
2. **Cleaning:**
   - Three runtimes stored in the rating column ("74 min") are set to missing.
   - `date_added` is parsed after trimming leading spaces. A plain parse silently drops 88 valid dates.
3. **Multi-value fields** (countries, genres, cast) are split, so each listed value is counted.
4. **Analysis by:** content type, release year and year added, country, genre, rating, cast, and duration (minutes for movies, seasons for shows).
5. **Findings are generated from the results**, so the text always matches the numbers.

## Run it

```bash
pip install -r requirements.txt
# download netflix_titles.csv into data/ (see data/README.md)
jupyter notebook notebooks/netflix_titles_analysis.ipynb
```

## Repository structure

```
notebooks/netflix_titles_analysis.ipynb   analysis with outputs
data/                                     download instructions and column descriptions
figures/                                  charts used above
archive/                                  original Colab notebook (first version)
```

## Limitations

This is catalogue metadata, not viewing data. It shows what Netflix offers, not what people watch. Titles can list several countries, genres and actors, so those counts exceed the number of titles. The data is a 2021 snapshot.

## Author

**Mohamed Lamarana Jalloh**, Public Health & Data Analyst
[Portfolio](https://jalloh-m-l-portfolio.web.app) · [LinkedIn](https://www.linkedin.com/in/jalloh-mohamed-l-97b1bb1a6/) · [Email](mailto:jallohmohamedlamarana3@gmail.com)

## Copyright

© 2026 Mohamed Lamarana Jalloh. **All rights reserved.** This project is public for viewing only. You may read it and link to it, but you may not copy, reuse or submit any part of it without my written permission. See [LICENSE](LICENSE). The dataset is not covered by this notice: the Netflix Movies and TV Shows dataset (Shivam Bansal, Kaggle) belongs to its creator and stays under its own terms. It is not stored in this repository.
