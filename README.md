# Netflix Titles Analysis

An exploratory data analysis of Netflix movies and TV shows using Python. The project examines catalogue metadata, including content types, release years, ratings, countries, genres, and cast credits.

## Project contents

- `Netflix_Titles_Analysis_Revised.ipynb` — revised notebook with clearer sections, data checks, reusable analysis steps, and improved visualizations.
- `Data Visualisation.ipynb` — original learning notebook. It is preserved as submitted.
- `Cleaned data from Oluwapelumi .ipynb` — a separate online-shopping customer-intention analysis. It is not part of the Netflix project and is retained temporarily until it can be placed in its own repository.

## Dataset

The revised notebook expects the `netflix_titles.csv` file from the **Netflix Movies and TV Shows** dataset by Shivam Bansal.

- Official dataset page: https://www.kaggle.com/datasets/shivamb/netflix-shows
- Expected file: `netflix_titles.csv`
- Expected fields: `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, and `description`.

The revised notebook now tries these options in order: (1) use `netflix_titles.csv` if it is beside the notebook; (2) download the CSV from the public [GitHub Gist source](https://gist.github.com/athphane/ae227169537f4e2333f269569ba4d82f); (3) offer a manual upload in Google Colab if the download fails. The dataset itself is not stored in this repository. The Kaggle dataset page remains the primary dataset reference.

## Tools

- Python
- Pandas and NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Analysis

The revised notebook covers:

1. Dataset structure and data quality
2. Movies versus TV Shows
3. Titles by release year
4. Content ratings
5. Countries of production
6. Genres
7. Cast credits
8. Movies and TV Shows by release year

## Important limitations

This is an analysis of catalogue metadata. It does not measure viewership, revenue, audience engagement, or title performance. Multi-country, multi-genre, and cast fields are expanded for counting, so their totals can exceed the number of titles.

The original notebook's saved outputs show 8,807 rows and 12 columns, which is consistent with the widely used Kaggle dataset. The revised notebook was run in Google Colab by the project owner and completed without errors. The committed notebook file may not include the executed outputs yet; save the executed copy with outputs if you want GitHub visitors to see the charts and results directly.

## Running the notebook

Install the dependencies:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Open the notebook in Google Colab or Jupyter. It will attempt to fetch the dataset automatically. You can also place `netflix_titles.csv` in the project folder. To run locally, open:

```bash
jupyter notebook Netflix_Titles_Analysis_Revised.ipynb
```
