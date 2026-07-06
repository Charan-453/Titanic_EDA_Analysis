# Titanic Dataset - Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The objective is to understand the dataset, identify missing values, analyze passenger survival patterns, and visualize important features using various charts.

## Objectives
- Load and explore the Titanic dataset.
- Check dataset structure and data types.
- Identify missing values.
- Check for duplicate records.
- Perform statistical analysis.
- Visualize the data using different plots.
- Draw meaningful insights from the dataset.

## Dataset
The dataset contains three CSV files:
- train.csv
- test.csv
- gender_submission.csv

The analysis in this project is performed using **train.csv**.

## Technologies Used
- Python 3.11
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook (VS Code)

## Libraries
```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

## Project Steps
1. Imported required libraries.
2. Loaded the dataset.
3. Displayed the first five records.
4. Checked dataset information.
5. Identified missing values.
6. Checked duplicate rows.
7. Performed descriptive statistics.
8. Created visualizations.
9. Analyzed the results.

## Visualizations
The project includes:
- Histograms
- Survival Count Plot
- Survival by Gender
- Survival by Passenger Class
- Fare Distribution
- Box Plot (Fare vs Pclass)
- Correlation Heatmap
- Age Distribution
- Embarked vs Survival

## Key Findings
- Dataset contains **891 rows** and **12 columns**.
- No duplicate rows were found.
- Missing values:
  - Age: 177
  - Cabin: 687
  - Embarked: 2
- Female passengers had a higher survival rate than males.
- First-class passengers had the highest survival rate.
- Most passengers belonged to the third class.
- Most passengers were between 20 and 40 years old.
- Fare distribution is right-skewed with several outliers.

## Conclusion
The analysis shows that passenger class, gender, age, and fare played a significant role in survival. Exploratory Data Analysis helped uncover important patterns and relationships within the Titanic dataset.

## Project Structure
```
Task-5/
│── titanic/
│   ├── train.csv
│   ├── test.csv
│   └── gender_submission.csv
│
├── eda.ipynb
├── titanic.py
└── README.md
```

## Author
**Y. N. Charan Reddy**
