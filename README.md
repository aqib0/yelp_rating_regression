# Yelp Rating Regression Predictor

A machine learning project that uses Yelp business, review, user, check-in, tip, photo, and combined reference data to investigate the factors associated with restaurant ratings and predict a restaurant's Yelp star rating.

## Project Overview

The goal of this project is to build and compare multiple linear regression models for predicting Yelp ratings. The analysis combines information from several Yelp JSON datasets, cleans and explores the merged data, tests different feature groups, and uses the best-performing model to predict the rating of a hypothetical restaurant.

## Key Questions

- Which business and customer-review features are most strongly associated with Yelp ratings?
- How well can multiple linear regression predict restaurant ratings?
- Does review sentiment provide more predictive value than business attributes alone?
- How does model performance change when different feature groups are used?

## Dataset

The notebook loads seven Yelp JSON files:

- `yelp_business.json` — business details and attributes
- `yelp_review.json` — aggregated review information
- `yelp_user.json` — aggregated reviewer information
- `yelp_checkin.json` — weekday and weekend check-ins
- `yelp_tip.json` — tip statistics
- `yelp_photo.json` — photo and caption statistics
- `yelp_data.json` — combined reference data used during initial exploration

The six feature-specific datasets are joined using `business_id`.

> The data files are not included in this repository. Place all seven JSON files in the same directory as the notebook before running it. Only upload or redistribute the data when its licence and source permit it.

## Workflow

1. Load and inspect the six JSON datasets.
2. Merge them into one DataFrame using left joins.
3. Remove non-modeling fields such as names, addresses, coordinates, and identifiers.
4. Fill missing activity values with zero.
5. Explore correlations between the available features and Yelp stars.
6. Split the data into training and testing sets.
7. Train multiple linear regression models using different feature groups.
8. Compare models using the coefficient of determination, or R².
9. Use the best-performing model to predict a hypothetical restaurant's rating.

## Models Compared

The notebook evaluates:

- Review length and review age
- Review sentiment only
- Binary business features
- Numeric features
- All available modeling features
- A custom subset containing sentiment, caption length, and price range

## Results

| Feature set | Training R² | Testing R² |
|---|---:|---:|
| Review length and review age | 0.083 | 0.081 |
| Review sentiment | 0.612 | 0.611 |
| Binary business features | 0.012 | 0.010 |
| Numeric features | 0.673 | 0.671 |
| All features | 0.681 | **0.678** |
| Custom feature subset | 0.628 | 0.628 |

The all-feature model produced the strongest test result, explaining approximately **67.8% of the variation** in Yelp ratings in the test set.

### Main Findings

- Average review sentiment was the strongest individual predictor in the fitted models.
- Binary business attributes alone provided very little predictive power.
- Review age and review length alone were not sufficient for accurate prediction.
- Combining review, user, business, check-in, tip, and photo features produced the best model.
- The final model predicted approximately **4.04 stars** for the hypothetical restaurant.

These results show associations within the dataset and should not be interpreted as proof that a feature directly causes a higher or lower rating.

## Technologies

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- scikit-learn

## Repository Structure

```text
yelp-rating-regression/
├── yelp_rating_regression.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

The seven Yelp JSON files should be stored locally beside the notebook. They are excluded from Git by `.gitignore`.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/yelp-rating-regression.git
cd yelp-rating-regression
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS or Linux:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `yelp_rating_regression.ipynb` and run the cells in order.

## Future Improvements

- Evaluate mean absolute error and root mean squared error alongside R².
- Compare linear regression with random forest, gradient boosting, and other nonlinear models.
- Use cross-validation for more reliable model comparison.
- Check regression assumptions and investigate influential outliers.
- Build a reusable preprocessing and training pipeline.
- Add feature-importance visualisations and save model outputs.
- Use a DataFrame with named columns for new predictions to avoid feature-name warnings.

## Author

**Aqib Guleria**

Data science project completed using Python, pandas, data visualisation, and scikit-learn.
