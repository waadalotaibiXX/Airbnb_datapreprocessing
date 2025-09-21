# Riyadh Airbnb Dataset - Cleaning & Preprocessing

## Project Summary
This project contains a cleaned version of the Riyadh Airbnb dataset after performing preprocessing steps.

- Rows: 2360  
- Columns: 20  
- Key cleaning steps:
  - Extracted the original ZIP file
  - Unified date formats
  - Filled missing values in the rating column using the median
  - Extracted rate and total_price from the price_items column
  - Converted amenityIds to a list and calculated amenities_count for each property

## Files Included
- data/raw_dataset.csv — original dataset before cleaning
- data/cleaned_dataset.csv — cleaned dataset ready for analysis
- notebooks/preprocessing.ipynb — full preprocessing steps in Pandas
- images/ — summary plots and visuals

## How to Use
1. Clone the repository:
   ```bash
   git clone https://github.com/Waadalotaibixx/riyadh-airbnb-cleaning.git
   2. Open the folder and launch the notebook in Jupyter:
   ```bash
   jupyter lab
   3. You can follow the preprocessing steps or directly use the cleaned dataset for analysis.

## Requirements
- Python >= 3.8
- Libraries: pandas, numpy, matplotlib, seaborn


   