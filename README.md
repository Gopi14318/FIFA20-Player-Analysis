# FIFA 20 Player Performance Analysis Using Machine Learning

## 1. Project Overview

This project focuses on analyzing FIFA 20 football player data using Python, Exploratory Data Analysis (EDA), and Unsupervised Machine Learning.

The main objective is to identify player performance patterns, understand relationships between different football attributes, and group players with similar skills using the K-Means Clustering algorithm.

The project also uses Principal Component Analysis (PCA) to reduce dimensionality and visualize player clusters.

## 2. Project Objectives

- Analyze FIFA 20 player performance and characteristics.
- Understand the distribution of player attributes.
- Identify relationships between important performance features.
- Perform data cleaning and preprocessing.
- Identify and analyze outliers.
- Apply feature selection and standardization.
- Group similar players using K-Means Clustering.
- Evaluate clustering performance using the Silhouette Score.
- Visualize clusters using PCA.

## 3. Dataset Information

**Dataset:** FIFA 20 Player Dataset

| Description | Details |
|---|---:|
| Original Records | 18,278 |
| Original Columns | 104 |
| Outfield Players | 16,242 |
| Goalkeepers Removed | 2,036 |
| Selected Clustering Features | 20 |

The dataset contains player information such as:
- Age and nationality
- Club and playing position
- Overall rating and potential
- Pace, shooting and passing
- Dribbling, defending and physical attributes
- Attacking, movement and mentality attributes

## 4. Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 5. Project Workflow

### Step 1: Data Loading and Understanding
- Imported the FIFA 20 dataset.
- Examined dataset dimensions and data types.
- Reviewed column information.
- Generated statistical summaries.
- Checked missing values and duplicate records.

### Step 2: Data Cleaning and Preprocessing
- Analyzed missing values and their percentages.
- Identified goalkeeper-related missing values.
- Removed goalkeeper records for outfield player analysis.
- Prepared relevant numerical attributes.
- Checked data consistency.

### Step 3: Exploratory Data Analysis (EDA)
- Analyzed player age and overall ratings.
- Studied player performance distributions.
- Created numerical and categorical visualizations.
- Examined relationships between player attributes.
- Performed correlation analysis.

### Step 4: Outlier Analysis
- Examined numerical feature distributions.
- Used visual methods to identify potential outliers.
- Studied unusual values in player attributes.

### Step 5: Feature Selection and Scaling
- Selected 20 relevant football performance features.
- Prepared the clustering dataset.
- Handled missing values using imputation.
- Applied StandardScaler to standardize numerical features.

### Step 6: K-Means Clustering
- Applied K-Means clustering to outfield players.
- Used the Elbow Method to analyze cluster numbers.
- Compared clustering performance across different K values.
- Evaluated cluster quality using the Silhouette Score.
- Analyzed cluster distributions and player attribute profiles.

### Step 7: Principal Component Analysis (PCA)
- Applied PCA for dimensionality reduction.
- Reduced the selected features to two principal components for visualization.
- Visualized player clusters in a two-dimensional space.
- Examined differences between the identified groups.

## 6. Machine Learning Techniques

**K-Means Clustering**

An unsupervised machine learning algorithm used to group players based on similarities in their performance attributes.

**Elbow Method**

Used to examine the relationship between the number of clusters and within-cluster sum of squares.

**Silhouette Score**

Used to evaluate how well-separated the generated clusters are.

**Principal Component Analysis (PCA)**

Used to reduce feature dimensions and visualize clustering patterns.

## 7. Key Findings

- The dataset contains 18,278 football players.
- Goalkeepers were separated from outfield players for focused performance analysis.
- A total of 16,242 outfield players were retained.
- Twenty relevant performance features were selected for clustering.
- K-Means identified groups of players with different attribute patterns.
- PCA helped visualize the resulting player groups.

## 8. Conclusion

This project demonstrates how Python, data analysis, and unsupervised machine learning can be used to explore football player performance.

Through data preprocessing, exploratory analysis, feature scaling, K-Means clustering, and PCA, the project identifies meaningful patterns and groups players based on their football attributes.

The analysis provides insights into player characteristics and demonstrates the practical application of machine learning in sports analytics.

## 9. Project Structure

```text
FIFA20-Player-Analysis/
│
├── FIFA20_Player_Analysis.ipynb
├── README.md
│
└── Dataset/
    └── players_20.csv
```

## 10. Author

GopiChand Thumati

GitHub: https://github.com/Gopi14318

Project: FIFA 20 Player Performance Analysis

Domain: Data Analytics and Machine Learning

Project Type:DataMites Capstone Project
