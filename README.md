<img width="850" height="672" alt="image" src="https://github.com/user-attachments/assets/a02bd881-b76e-4cf8-8cdd-2875685f1ee8" /># Big Data Course — SparkSQL & Jupyter Exercise

**Submitted by:**    Ori 
**Notebook:** [`simpsons_sparksql.ipynb`](./simpsons_sparksql.ipynb)

## Overview
This repository contains the SparkSQL training exercise executed in a local PySpark + Jupyter Notebook environment using **The Simpsons Dataset** (from Kaggle).  
All queries and saved outputs are included directly inside `simpsons_sparksql.ipynb`.

## Dataset & Temporary Views
The following CSV files were loaded into Spark DataFrames and registered as temporary SQL views:
- `simpsons_script_lines.csv` → `lines_table`
- `simpsons_locations.csv` → `locations_table`
- `simpsons_episodes.csv` → `episodes_table`

## Queries Implemented in the Notebook
1. **Springfield Locations:** Print the first 50 locations containing `"Springfield"` (case-insensitive).
2. **Quotes in Jerusalem (`JOIN`):** Join `lines_table` with `locations_table` to display 20 spoken quotes from locations containing `"Jerusalem"`.
3. **Top 20 Most Frequent Locations (`GROUP BY`):** Count spoken dialogue lines per location and list the top 20 locations in descending order.
4. **Seasons Ranked by IMDB Rating:** Aggregate `episodes_table` by season to show season number, episode count, and average IMDB rating sorted from highest to lowest across all seasons.
5. **Custom Question : Mentions of Haifa:** Join `lines_table` and `episodes_table` to find when `"Haifa"` was mentioned in the series, along with the episode details, character, and full quote.
<img width="600" height="338" alt="I didn’t expect to find Haifa " src="https://github.com/user-attachments/assets/c7f04c60-6428-4c4d-92f3-592bf13f9267" />
