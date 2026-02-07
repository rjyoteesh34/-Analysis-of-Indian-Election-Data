# Indian Election Data Analysis (Lok Sabha & Vidhan Sabha)

## 📌 Project Overview

This project presents a comprehensive analysis of election data from Vidhan Sabha (State Assembly) and Lok Sabha (Parliamentary) elections in India. The primary objective is to uncover insights into electoral dynamics such as voter turnout, party performance, candidate demographics, vote distribution, and incumbency patterns.

The study highlights national-level trends and includes a specific deep-dive case study into the electoral history of **Uttar Pradesh**.

## 🚀 Objectives

- **Data Cleaning:** Handle missing values, standardize party names, and normalize gender data.
- **Exploratory Analysis:** Visualize voter turnout, gender participation, and party dominance over time.
- **Statistical Analysis:** Apply Gini coefficient, Skewness, Kurtosis, and T-tests to understand vote distribution inequality and demographic differences.
- **Case Study:** Detailed analysis of political trends in Uttar Pradesh.

## 🛠️ Tools & Technologies

- **Language:** Python 3.x
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels
- **Environment:** Google Colab / Jupyter Notebook

## 📂 Dataset

The analysis uses data from the **Election Commission of India (ECI)**:

1. `ind_lok.csv`: Parliamentary election data.
2. `ind_vidhan.csv`: State Assembly election data.

## ⚙️ Methodology

1. **Data Loading:** Inspection of shape, null values, and data types.
2. **Data Cleaning:**
   - **Vidhan Sabha:** Imputed `partyabbre` and `ac_name`; filled missing gender with "U"; dropped rows with missing vote totals.
   - **Lok Sabha:** Unified party names (e.g., INC(I) → INC); handled missing PC types.
3. **Statistical Analysis:** Used Gini Coefficient for inequality, T-tests for gender vote comparison, and ANOVA for variance analysis.

## 📊 Key Insights

- Analysis of voter turnout trends over decades.
- Assessment of the "Gender Gap" in Indian politics regarding candidate representation and vote share.
- Identification of dominant parties and shifting power dynamics in Uttar Pradesh.

## 📝 How to Run

1. Open the project in **Google Colab**.
2. Upload `ind_lok.csv` and `ind_vidhan.csv` to the session storage.
3. Run the cells sequentially to reproduce the cleaning, visualization, and statistical tests.
