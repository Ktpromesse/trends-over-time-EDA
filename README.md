# Trends Over Time: Exploratory Data Analysis

An exploratory data analysis of seven development indicators for eight African countries, 2000–2023, using Python and Jupyter.

> **The data is synthetic.** The values are invented. They are not real statistics for any country and must not be cited.

## Objectives

- Find which series rise, fall or stay flat.
- Compare Rwanda with the other seven countries.
- Look for sudden breaks in any year.
- See whether variation is mostly between countries or over time.
- Examine how the indicators relate to each other.
- Check how gaps and errors affect the answers.

## Dataset

`trends_over_time_eda.csv` is in long format: one row is one indicator value for one country in one year. It has 1,346 rows and 10 columns (1,331 rows after removing duplicates).

- **Countries:** Burundi, DR Congo, Ethiopia, Kenya, Rwanda, Tanzania, Uganda, Zambia
- **Indicators:** total population, GDP per capita, life expectancy, electricity access, maize yield, primary school gross enrollment, urban population share
- **Columns:** `year`, `country_code`, `country_name`, `indicator_code`, `indicator_name`, `indicator_category`, `value`, `unit`, `reporting_status`, `data_origin`

See [`data_dictionary_trends_over_time.md`](data_dictionary_trends_over_time.md) for full definitions.

## Tools and libraries

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, seaborn and SciPy.

## Project files

```text
.
├── README.md
├── EDA_Report.docx                      # Written report with figures
├── trends_over_time.ipynb      # Main analysis notebook
└──  trends_over_time_eda.csv             # Dataset

```

Running the notebook also saves these figures in the same folder: `04_rwanda_vs_peers.png`, `06_boxplots.png`, `07_correlations.png` and `08_pairs.png`.

## Main EDA activities

1. Data loading and structure checks
2. Data quality audit: country names, duplicates, missing values, time coverage, units, invalid values and outliers
3. Cleaning
4. Univariate analysis
5. Trend slopes with 95% confidence intervals
6. Comparison of Rwanda with the other countries
7. Year-on-year change detection
8. Between-country and within-country variation
9. Spearman correlations (levels, within-country and yearly changes)
10. Indexed GDP per capita and period averages
11. Robustness checks

Invalid values are set to missing in a new column, so the original numbers are kept. Missing values are not imputed in the main analysis:

```python
invalid = (
    ((df['indicator_code'] == 'LIFE_EXPECTANCY') & (df['value'] == 999))
    | ((df['indicator_code'] == 'PRIMARY_ENROLLMENT') & (df['value'] == 915))
    | ((df['indicator_code'] == 'POP_TOTAL') & (df['value'] < 1_000_000))
)
df['value_clean'] = df['value'].mask(invalid)
```

## Important findings

- **Data quality:** 13 spellings for 8 country names, 15 duplicate rows, 39 missing values and 8 invalid or implausible values.
- **Trends:** population, life expectancy and electricity access rise in all eight countries. Most other series rise too, but maize yield is noisy.
- **Rwanda:** fastest rise in electricity access and life expectancy. Above the other countries' median for primary enrollment in every year, and below it for urban share and population in every year.
- **Variation:** differences between countries dominate for five of the seven indicators.
- **Relationships:** levels are strongly correlated, largely alongside shared upward trends. Year-to-year changes are barely correlated. No causal claim is made.
- **Robustness:** leaving invalid values in would reverse the direction of three trends.

## Setup and running

1. Download or clone this repository and open a terminal in its folder.
2. Create a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
.venv\Scripts\activate           # Windows
```

3. Install the libraries:

```bash
pip install numpy pandas matplotlib seaborn scipy jupyter
```

4. Open the notebook and choose **Restart Kernel and Run All Cells**:

```bash
jupyter notebook trends_over_time_reviewed.ipynb
```

Keep the CSV file in the same folder as the notebook, because it is loaded with a relative path.

The notebook was last run successfully with Python 3.12.3, pandas 3.0.6, NumPy 2.5.4, Matplotlib 3.11.2, seaborn 0.13.2 and SciPy 1.18.1.

## Conclusion

The synthetic data shows mostly upward trends, clear differences between countries and a mixed position for Rwanda across indicators. Cleaning had a direct effect on the results. The findings describe this dataset only; missing values are unexplained, smaller errors may remain, and the linear trends are a simplification.
