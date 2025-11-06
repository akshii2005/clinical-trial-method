Overview

This project focuses on Survival Analysis in the context of clinical trials to evaluate treatment efficacy and patient survival outcomes. It utilizes real-world medical data to explore how different treatments and patient characteristics influence survival time.

The goal is to apply statistical modeling and visualization techniques to understand and compare treatment performance while gaining hands-on experience with data cleaning, transformation, and advanced survival analysis tools.

🎯 Objectives

Analyze time-to-event (survival) data effectively.

Compare and interpret survival probabilities across treatment groups.

Identify key patient features affecting survival using statistical models.

Perform hypothesis testing to validate treatment effectiveness.

Gain practical exposure to Kaplan–Meier, Cox Proportional Hazards, and Time-Varying Covariate Models.

🧪 Dataset

Source: Veteran Dataset – Samatrix Data Repository

Each record represents a patient in a clinical trial, containing details such as:

Survival time

Treatment type

Cell type

Performance score

Prior therapy

Event indicator (death or censored)

⚙️ Tools and Libraries

Python 3.x

Jupyter Notebook

Pandas – Data manipulation

Matplotlib – Visualization

Lifelines – Survival analysis

NumPy – Numerical operations

SciPy – Statistical testing

🧩 Key Analytical Steps
1. Set Up and Import Tools

Install and import essential libraries, including lifelines, pandas, and matplotlib.

2. Load and Inspect Data

Read and explore the dataset, check for missing values, and identify key features for survival analysis.

3. Kaplan–Meier Survival Analysis

Generate survival curves to visualize survival probabilities and compare treatment groups.

4. Median Survival Time

Calculate median survival for each treatment group to assess effectiveness.

5. Log-Rank Test

Conduct statistical comparison of survival times between groups.

6. Cox Proportional Hazards Model

Model multiple risk factors simultaneously to identify variables influencing survival outcomes.

7. Time-Varying Covariate Model

Incorporate changing patient conditions and treatment effects over time.

8. Data Validation and Cleaning

Check for missing, invalid, or redundant data to ensure modeling accuracy.

9. Visualization

Plot survival curves, hazard ratios, and confidence intervals for better interpretation.
