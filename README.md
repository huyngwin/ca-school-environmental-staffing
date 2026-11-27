# Environmental Staffing in California School Districts

An analysis for the **Ten Strands** research project (Fall 2025) of how 938 California school districts staff and pay for environmental and sustainability roles, and how that relates to local political context.

## What the notebook does (`notebooks/staffing_analysis.ipynb`)

- Merges district master data, collected staffing data and county living-wage data.
- Uses regex to pull salaries out of free-text job postings.
- Imputes missing 2024 political-leaning values from 2020 values.
- Compares staff counts and salary investment by district political leaning.
- Tests the correlation between political context and environmental initiatives, then runs a regression of environmental action on political leaning by locale.
- Compares salary levels across districts for each role, relative to the local living wage.

## Run it

```bash
pip install pandas numpy scipy matplotlib seaborn
```

The notebook was written in Google Colab and reads CSVs from `My Drive/Ten Strands/`. The data files are not included.
