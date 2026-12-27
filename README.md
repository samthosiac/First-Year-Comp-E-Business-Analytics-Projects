# 📊 Business Analytics Coursework: Python & R

**First-year data analytics work from George Washington University: cleaning real datasets, testing hypotheses, building predictive models and explaining the results.**

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20scikit--learn-3776AB?logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-dplyr%20%7C%20readxl-276DC3?logo=r&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)

By [Sam-Haendell Thosiac](https://sam-thosiac-portfolio.vercel.app/), Computer Engineering & Business Analytics, GWU.

---

## Skills shown

- **Data wrangling:** loading, merging and cleaning CSV and Excel data in pandas and R
- **Statistics:** choosing and interpreting hypothesis tests (ANOVA-style comparisons, regression)
- **Machine learning:** linear regression, decision trees, classification and PCA with scikit-learn
- **Visualization:** matplotlib and seaborn charts that answer a specific question
- **Communication:** every notebook explains *why* a method was chosen and what the results mean

## Notebooks

| # | Notebook | Topic | Data | Tools |
|---|---|---|---|---|
| 1 | [`SHWT_ASSN_01`](SHWT_ASSN_01.ipynb) | Python fundamentals: string formatting, lists, dictionaries, loops | Practice inputs | Python |
| 2 | [`ASSN_02`](Sam_Haendell_Thosiac_ASSN_02.ipynb) | R fundamentals, and moving between R and Python in one notebook | Practice inputs | R, Python |
| 3 | [`ASSN_03`](ASSN_03_Sam_Haendell_Thosiac.ipynb) | Exploring and summarizing a flights dataset in both Python and R | Flights | pandas, NumPy, R |
| 4 | [`ASSN_04`](ASSN_04_Animal_Shelter_Group_2_MSR.ipynb) | Which breed types are found most at which shelter locations? *(group project)* | Animal shelter records | R |
| 5 | [`ASSN_05`](ASSN_5_Sam_Haendell_Thosiac.ipynb) | Combining many files into one crime dataset and finding patterns by year and time of day | Crime records (multiple files) | pandas, matplotlib, R |
| 6 | [`ASSN_06`](ASSN_06_Sam_Haendell_Thosiac.ipynb) | Statistical tests: do regions differ in GDP per capita? | World Bank Development Indicators | pandas, statsmodels, seaborn |
| 7 | [`ASSN_07`](ASSN_07_Sam_Haendell_Thosiac.ipynb) | Predicting diamond prices: linear regression vs. decision tree regressor | Diamonds | scikit-learn |
| 8 | [`ASSN_08`](ASSN_08_Sam_Haendell_Thosiac.ipynb) | Principal component analysis on company financial fundamentals | Company fundamentals and securities | scikit-learn (PCA), seaborn |
| 9 | [`ASSN_09`](In_Class_ASSN_9_.ipynb) | What factors lead to cancelled hotel bookings? *(pair project)* | Hotel bookings | scikit-learn, statsmodels |
| — | [`ShieldOps_SLP_2`](ShieldOps_SLP_2.ipynb) | Data-quality check for my ShieldOps network-traffic project (DNSC 4211) | Cybersecurity network flows | pandas, seaborn |

## Highlights

- **Model comparison (ASSN_07):** on test data, the decision tree regressor beat linear regression on root mean square error for predicting diamond prices.
- **Dimensionality reduction (ASSN_08):** standardized company fundamentals and used explained variance to decide how many principal components to keep.
- **From data to a recommendation (ASSN_09):** identified booking factors linked to cancellations, such as the City Hotel's higher cancellation rate, and turned them into suggestions for the hotel group.
- **Real project:** the ShieldOps notebook became a full classification project. See [ShieldOps](https://github.com/samthosiac/shieldops).

## Collaborators

- **ASSN_04:** Group 2, with Manuela Mouafo and Rodrigo Hache Caro
- **ASSN_09:** with Manuela Mouafo

All other notebooks are individual work.

## Running the notebooks

1. Open a notebook in **Jupyter** or **Google Colab**. Some were written in Colab.
2. Datasets are **not included** in this repository. Each notebook loads its data by file name, for example `diamonds.xlsx`, so place the matching file next to it.
3. Notebooks that mix R and Python use R cell magic (`%%R`), which requires `rpy2` and an R installation.
