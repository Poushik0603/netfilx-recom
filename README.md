# Netflix Recommendation Engine

This project is a notebook-based movie recommendation system built on the Netflix Prize dataset. It uses collaborative filtering with Singular Value Decomposition (SVD) from `scikit-surprise` to learn user preferences and estimate movie ratings.

## Project Overview

The main workflow lives in [main_notebook.ipynb](main_notebook.ipynb). The notebook:

1. Loads the Netflix ratings data from `combined_data_1.txt.zip`
2. Converts the raw movie-header format into a structured ratings table
3. Filters sparse users and movies to reduce noise
4. Trains an SVD recommendation model
5. Evaluates the model using RMSE and MAE
6. Generates movie recommendations for a sample user

## Files

- `main_notebook.ipynb` - main analysis and recommendation notebook
- `movie_titles.csv` - movie ID to title/year mapping
- `combined_data_1.txt.zip` - compressed Netflix ratings dataset chunk
- `SVD theory.pdf` - reference document for the recommendation approach
- `.gitignore` - excludes generated files and large local artifacts
- `requirements.txt` - Python dependencies needed to run the notebook

## Dataset Format

The ratings file uses the Netflix Prize format:

- A line like `1:` marks the start of ratings for a movie
- Following lines contain `CustomerID,Rating,Date`

The notebook reconstructs a clean table with:

- `CustID`
- `Rating`
- `Movie_Id`

## Model Used

The recommender uses `surprise.SVD`, a matrix factorization algorithm. It learns latent features for both users and movies, then predicts how a user might rate a movie they have not seen.

The notebook currently evaluates the model with 3-fold cross-validation and reports approximately:

- RMSE: `0.968`
- MAE: `0.758`

## Setup

Create a virtual environment and install dependencies:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Then launch Jupyter:

```powershell
jupyter notebook
```

Open `main_notebook.ipynb` and run the cells in order.

## Notes For GitHub

- Do not commit extracted dataset files such as `.tmp_unzipped/`
- `combined_data_1.txt.zip` is larger than GitHub's standard file size limit, so keep it local unless you use Git LFS
- Large datasets can exceed GitHub size limits; if needed, upload only the notebook/code and explain how to obtain the data separately
- This repository is currently notebook-first and meant for academic/demo use

## Suggested Future Improvements

- Convert notebook logic into reusable Python scripts or modules
- Add a proper train/test split for final model training
- Exclude already-rated movies from recommendations
- Add visualizations and recommendation examples for multiple users
- Use more than one Netflix data chunk for stronger coverage
