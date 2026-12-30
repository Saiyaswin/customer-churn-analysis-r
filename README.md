
<div align="center">

# 🌸 Iris Data Analysis & Classification Using R

### End-to-End Statistical Analysis and Machine Learning

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=for-the-badge&logo=rstudio&logoColor=white)
![Tidyverse](https://img.shields.io/badge/Tidyverse-1A162D?style=for-the-badge&logo=tidyverse&logoColor=white)
![ggplot2](https://img.shields.io/badge/ggplot2-276DC3?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge)
![Classification](https://img.shields.io/badge/Classification-Binary-success?style=for-the-badge)

*Exploring statistical analysis, data visualization
and predictive modelling using R.*

</div>

---

## 📌 Project Overview

This project demonstrates an end-to-end data
science learning workflow using the R
programming language.

The implementation uses the Fisher/Anderson
Iris dataset for exploratory data analysis,
data wrangling, visualization, statistical
classification and model performance evaluation.

The repository includes weekly R scripts,
processed datasets and project reports.

The original project planning phase focused
on customer churn analysis. However, the
published implementation uses the Iris
dataset as a classification exercise.

---

## 📊 Project Highlights

| Component | Details |
|---|---|
| Programming Language | R |
| Dataset | Fisher/Anderson Iris Dataset |
| Total Observations | 150 |
| Flower Species | 3 |
| Numerical Input Features | 4 |
| Problem Type | Binary Classification |
| Target | Setosa vs. Non-Setosa |
| Model Configurations | 3 |
| Final Model Comparison | Decision Tree and LDA |
| Development Structure | Five weekly stages |

---

## 🎯 Project Objectives

- Understand statistical data analysis using R.
- Perform exploratory data analysis.
- Develop data cleaning and wrangling skills.
- Create meaningful data visualizations.
- Prepare datasets for machine learning.
- Build statistical classification models.
- Evaluate models using appropriate metrics.
- Communicate findings through structured reports.

---

## 🌸 Dataset Overview

The Iris dataset is included with R and
contains measurements from three species
of Iris flowers.

| Species | Observations |
|---|---:|
| Iris Setosa | 50 |
| Iris Versicolor | 50 |
| Iris Virginica | 50 |
| Total | 150 |

### Dataset Features

| Feature | Description |
|---|---|
| Sepal.Length | Sepal length in centimeters |
| Sepal.Width | Sepal width in centimeters |
| Petal.Length | Petal length in centimeters |
| Petal.Width | Petal width in centimeters |
| Species | Flower species |

### Binary Target Engineering

The modelling script creates a binary target:

- `Yes` — Iris Setosa
- `No` — Iris Versicolor or Iris Virginica

The original species column is not used
as a predictive feature.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | R |
| Development | RStudio |
| Data Manipulation | tidyverse, dplyr |
| Visualization | ggplot2, corrplot |
| Machine Learning Utilities | caret |
| Logistic Regression | stats::glm |
| Decision Tree | rpart |
| Linear Discriminant Analysis | MASS |
| Model Evaluation | pROC |
| Reporting | Weekly project documents |
| Version Control | Git, GitHub |

---

## 🏗️ Project Workflow

```mermaid
flowchart TD
    A[Project Planning] --> B[Iris Dataset]
    B --> C[Exploratory Data Analysis]
    C --> D[Data Visualization]
    D --> E[Data Wrangling]
    E --> F[Feature and Target Preparation]
    F --> G[Stratified Train-Test Split]
    G --> H[Logistic Regression]
    G --> I[Decision Tree]
    G --> J[Linear Discriminant Analysis]
    I --> K[Model Evaluation]
    J --> K
    K --> L[Model Comparison]
    L --> M[Final Reporting]
```

---

## 📅 Weekly Project Structure

### Week 1 — Project Planning

The initial planning document covers:

- Problem definition.
- Project objectives.
- Research questions.
- Proposed methodology.
- Expected deliverables.
- Project timeline.
- Risk management.

The original plan describes customer churn
as a proposed business classification problem.

### Week 2 — Exploratory Data Analysis

The EDA script uses the Iris dataset.

Implemented analysis includes:

- Dataset inspection.
- Missing-value checks.
- Duplicate detection.
- Descriptive statistics.
- Species distribution.
- Feature relationships.
- Correlation analysis.

### Visualizations

- Petal length histogram.
- Petal length versus petal width scatter plot.
- Sepal length box plots by species.
- Species distribution bar chart.
- Feature correlation matrix.

### Week 3 — Data Wrangling & Preprocessing

The preprocessing scripts cover:

- Data type conversion.
- Missing-value inspection.
- Invalid measurement checks.
- Column selection.
- Record filtering.
- Sorting.
- Derived feature creation.
- Group-wise summary statistics.
- Processed CSV export.

#### Derived Feature

Petal size is categorized as:

| Category | Petal Length |
|---|---|
| Small | Below 2 cm |
| Medium | 2 to below 5 cm |
| Large | 5 cm or above |

### Week 4 — Machine Learning

The modelling script creates a binary
classification task using Iris measurements.

It develops and evaluates statistical models
using the same predictive input features.

### Week 5 — Final Reporting

A final project report is included in the
repository, alongside the weekly documents
and implementation materials.

---

## 🧠 Statistical Classification Models

### 1. Logistic Regression

A binomial generalized linear model is used
as an initial classification approach.

The script notes that separation between
classes may result in convergence warnings.

Logistic Regression is not included in the
final two-model comparison.

### 2. Decision Tree

The rpart package is used to build a
classification tree.

The model uses four flower measurement
features to distinguish Setosa from other
Iris species.

### 3. Linear Discriminant Analysis (LDA)

The MASS package is used to implement
Linear Discriminant Analysis.

LDA explores how linear combinations of
numerical features separate the two classes.

---

## 🔬 Training and Evaluation Strategy

The modelling script uses:

- An 80:20 stratified train-test split.
- Reproducible random seed of 123.
- Four numerical input features.
- Binary class labels.
- Decision Tree and LDA comparison.

### Expected Dataset Split

| Dataset | Observations |
|---|---:|
| Training | 120 |
| Testing | 30 |

---

## 📈 Model Evaluation

The final comparison evaluates Decision Tree
and Linear Discriminant Analysis using:

- Confusion matrix.
- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC curve.
- Area Under the Curve (AUC).

The script calculates evaluation metrics
and generates performance comparison plots.

Numerical performance results should be
reported after running and verifying the
current scripts.

No independently verified model accuracy
is claimed in this README.

---

## 📁 Repository Structure

```text
customer-churn-analysis-r/
├── README.md
├── Week_1_Project_Plan.docx
├── Week_2_EDA_and_Visualization_R.docx
├── Week_3_Data_Wrangling_and_Preprocessing_Humanized.docx
├── Week_4_Model_Building_and_Predictive_Analysis.R
├── Week_4_Model_Building_and_Predictive_Analysis_R.docx
├── Week_5_Final_Project_Report_R.docx
├── iris_eda_dataset.csv
├── iris_cleaned_week3.csv
├── iris_modeling_dataset.csv
├── week2_eda.R
├── week3_data_wrangling.R
└── week3_data_wrangling_with_outputs.R
```

### Project Resources

- [Exploratory Data Analysis](week2_eda.R)
- [Data Wrangling](week3_data_wrangling.R)
- [Machine Learning Models](Week_4_Model_Building_and_Predictive_Analysis.R)
- [Final Project Report](Week_5_Final_Project_Report_R.docx)

---

## 🚀 Installation & Execution

### 1. Clone the Repository

```bash
git clone https://github.com/Saiyaswin/customer-churn-analysis-r.git
cd customer-churn-analysis-r
```

### 2. Install R and RStudio

Install the R programming environment and
open the project scripts in RStudio.

### 3. Install Required Packages

```r
install.packages(c(
  "tidyverse",
  "corrplot",
  "caret",
  "rpart",
  "MASS",
  "pROC"
))
```

### 4. Load the Dataset

```r
data(iris)
head(iris)
```

The Iris dataset is available directly
in the standard R datasets package.

### 5. Execute Project Scripts

Run the analysis and modelling scripts
in their intended weekly order.

Review and correct any script formatting
issues before execution.

The Week 3 data wrangling script contains
an uncommented explanatory line that may
cause an R parsing error.

---

## ⚠️ Limitations

- The project uses a small educational dataset.
- The target is flower classification,
  not customer churn.
- Setosa can be relatively easy to separate
  from the other Iris species.
- A small test set may produce unstable
  generalization estimates.
- Logistic Regression may encounter
  separation or convergence warnings.
- Script execution and recorded reports
  require independent verification.

---

## 🔮 Future Enhancements

- Correct remaining script formatting issues.
- Add reproducible evaluation outputs.
- Compare additional classification models.
- Implement cross-validation.
- Develop a separate customer churn project
  with an appropriate customer dataset.
- Build an interactive R Shiny dashboard.
- Improve automated reporting.

---

## 📚 Skills Demonstrated

- R Programming
- Exploratory Data Analysis
- Data Visualization
- Statistical Analysis
- Data Wrangling
- Feature Engineering
- Binary Classification
- Logistic Regression
- Decision Trees
- Linear Discriminant Analysis
- ROC-AUC Evaluation
- Technical Reporting

---

## 👨‍💻 Author

<div align="center">

### Vechham Sai Yaswin

**Data Science Consultant Intern | AI & ML Graduate**

[![GitHub](https://img.shields.io/badge/GitHub-Saiyaswin-181717?style=for-the-badge&logo=github)](https://github.com/Saiyaswin)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/vechhamsaiyaswin/)

</div>
