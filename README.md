# IMDb Top Movies — Exploratory Data Analysis

## Project Overview
This project performs Exploratory Data Analysis (EDA) on an IMDb Top Movies dataset to uncover trends and patterns in movie ratings, runtime, genres, popularity, and release years.

## Objectives
- Clean and preprocess the movie dataset
- Explore distributions and descriptive statistics
- Analyze rating, runtime, votes, genres, and release-year patterns
- Investigate relationships between ratings and audience engagement
- Generate visual insights and summarize key findings

## Dataset
The notebook uses the IMDb Top Movies dataset covering movies listed from 1980 to 2026. The dataset contains movie identifiers, titles, release years, runtime, genres, average ratings, number of votes, and IMDb URLs.

**Note:** The original raw dataset is not included in this repository package. Place `imdb_top_movies_1980_2026.csv` inside the `data/` folder before running the notebook.

## Data Preparation
The analysis includes missing-value handling, duplicate checking/removal, and removal of the IMDb URL field because it is not required for the analytical work.

## Analysis Covered
- Dataset structure and data types
- Descriptive statistics
- Missing-value analysis
- Duplicate analysis
- Rating distribution
- Runtime distribution
- Release-year trends
- Ratings and votes relationship
- Genre analysis
- Correlation analysis
- Key observations and conclusion

## Key Takeaways
The analysis indicates that most movies fall within a moderate rating range, runtimes are commonly around the 90–120 minute range, movie production increases over the later years of the dataset, and audience engagement tends to be stronger for well-rated movies.

## Tools & Libraries
- Python
- Pandas
- Matplotlib
- Seaborn

## Repository Structure
```text
imdb-movies-eda/
├── README.md
├── imdb_movies_eda.ipynb
├── requirements.txt
└── data/
    └── DATASET_README.md
```
