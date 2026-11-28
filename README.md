# akshithasd18-week3-python-data-wrangling
# Week 3 – Python & Data Wrangling

This repository contains the Week 3 Data Analyst course assignment using Pandas.

## Files
- `week3_data_wrangling.ipynb` — notebook with code, explanations, cleaning steps, filters, new columns, and visualizations.
- `data.csv` — original dataset provided for the exercise.
- `cleaned_data.csv` — cleaned output generated using the same steps.

## Assignment tasks
- Inspect a messy dataset
- Handle missing values and duplicates
- Clean date formatting
- Filter rows
- Create new columns
- Plot data using Matplotlib

## How to run
1. Open the notebook in Google Colab or Jupyter.
2. Upload `data.csv` in the same notebook workspace (alongside the notebook).
3. Run all cells from top to bottom.
4. The last cell writes `cleaned_data.csv`.

## Cleaning choices
- Removed duplicate rows.
- Standardized and parsed dates; dropped rows with missing/unparseable dates.
- Filled missing Calories using the median.
- Replaced Duration values above 120 minutes with the median of values at or below 120 minutes as an exercise assumption; validate this rule in real analysis.
- Added `Calories_per_minute` and `Workout_Type` columns.
- Filtered workouts lasting at least 45 minutes as an example.
