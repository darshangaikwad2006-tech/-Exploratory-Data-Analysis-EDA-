# EDA: Used-Car Listings (VirtualWorks Data Science Internship, Task 1)

Exploratory data analysis of 4,269 synthetic used-car listings from 12 Indian cities.

## Dataset
- **File:** `used_car_listings.csv` (with `data_dictionary.csv`)
- **Source:** VirtualWorks practice dataset (synthetic)
- **Licence:** free to use for this internship. The data describes no real person or listing.

## What's in the notebook (`eda_used_cars.ipynb`)
1. Column-by-column description: type, meaning, missing values
2. Summary statistics and value counts
3. Data problems noticed (to be fixed in Task 2): duplicate IDs, inconsistent spellings, impossible km and price values, missing values
4. Eight charts (histogram, box plots, bar charts, scatter plot, correlation heatmap), each with a title, axis labels and a one-line takeaway
5. Five insights, each backed by a chart or a number
6. Three questions for further analysis

The raw data is left untouched. Charts use a lightly standardised copy (`plot_df`); the notebook states exactly what was changed. Full cleaning is Task 2.

## Headline findings
- Median asking price is 3.41 lakh; the raw mean is inflated by three typo prices (980 to 1,450 lakh).
- Model year has the strongest link to price (r = +0.66).
- SUVs (median 5.83 lakh) ask far more than hatchbacks (2.36 lakh).
- Kilometres and price are negatively correlated (r = -0.48), but kilometres also track age (r = -0.71), so this is not evidence that mileage *causes* lower prices.
- First-owner cars and automatics ask more, but these groups differ in other ways too. Correlation is not shown as causation anywhere in the notebook.

## How to run
1. Open `eda_used_cars.ipynb` in Jupyter or Google Colab.
2. Put `used_car_listings.csv` (and optionally `data_dictionary.csv`) in the same folder, or upload them in Colab's Files panel.
3. Run all cells top to bottom. Requires `pandas`, `numpy`, `matplotlib`, `seaborn`.
