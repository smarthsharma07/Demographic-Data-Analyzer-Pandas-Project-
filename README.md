# Demographic-Data-Analyzer-Pandas-Project-
# Demographic Data Analyzer (Pandas Project)

This project analyzes demographic data extracted from the 1994 U.S. Census database using **Python and Pandas**.  
It is part of the freeCodeCamp *Data Analysis with Python* certification.

The goal is to answer a set of statistical and conditional questions about income, education, work hours, race, and country using efficient Pandas operations.

---

## Dataset

- **Source:** UCI Machine Learning Repository  
- **Dataset:** Adult Census Income (1994)
- **File:** `adult.data.csv`
- **Rows:** ~32,000
- **Columns:** 15

The dataset includes attributes such as age, education, occupation, hours worked per week, native country, and salary (`<=50K` or `>50K`).

---

## Questions Answered

The script computes the following:

1. Number of people of each race
2. Average age of men
3. Percentage of people with a Bachelor’s degree
4. Percentage of people with advanced education (Bachelors, Masters, Doctorate) earning more than 50K
5. Percentage of people without advanced education earning more than 50K
6. Minimum number of hours worked per week
7. Percentage of people earning more than 50K among those who work the minimum hours
8. Country with the highest percentage of people earning more than 50K
9. Highest earning percentage for that country
10. Most popular occupation for people earning more than 50K in India

All percentage values are rounded to **one decimal place**, as required.

---

## Technologies Used

- Python 3
- Pandas
- NumPy (indirectly via Pandas)
- unittest (for automated testing)

---

## Project Structure
```demographic-data-analyzer/
├── demographic_data_analyzer.py # Main analysis logic
├── main.py # Local testing runner
├── test_module.py # Unit tests (provided by FCC)
├── adult.data.csv # Dataset
└── README.md  
```
