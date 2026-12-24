# FIFA 20 Player Performance Analysis Using Machine Learning

## Project Overview
This project analyzes FIFA 20 player data to understand player performance, identify important attributes, and group players based on their skills using unsupervised machine learning techniques.

The main objective is to explore player characteristics and discover meaningful performance groups using K-Means Clustering.

## Dataset
- Dataset: FIFA 20 Player Dataset
- Original Dataset Shape: 18,278 rows and 106 columns
- Outfield Players: 16,242
- Goalkeepers Removed: 2,036

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Understanding
- Imported the FIFA 20 dataset.
- Examined dataset structure, shape, and data types.
- Identified missing values and duplicate records.

### 2. Data Cleaning and Preprocessing
- Handled missing values.
- Checked and treated outliers.
- Removed goalkeeper records to focus on outfield players.
- Selected relevant player performance attributes.

### 3. Exploratory Data Analysis (EDA)
- Analyzed player attributes and performance distributions.
- Created visualizations to understand player characteristics.
- Performed correlation analysis.
- Studied relationships between important features.

### 4. Feature Engineering and Scaling
- Selected 20 relevant performance features.
- Applied StandardScaler to standardize the selected features.
- Prepared the data for clustering.

### 5. K-Means Clustering
- Applied K-Means clustering.
- Used the Elbow Method to examine the optimal number of clusters.
- Evaluated cluster quality using the Silhouette Score.
- Analyzed player groups based on their average attributes.

### 6. Principal Component Analysis (PCA)
- Applied PCA for dimensionality reduction.
- Visualized player clusters in two dimensions.
- Examined the distribution of players across clusters.

## Machine Learning Techniques
- K-Means Clustering
- Principal Component Analysis (PCA)
- StandardScaler
- Elbow Method
- Silhouette Score

## Key Findings
- Identified different player performance patterns.
- Grouped outfield players based on their attributes.
- Explored similarities and differences between player clusters.
- Used PCA to visualize the clustering results.

## Conclusion
This project demonstrates how data analysis and unsupervised machine learning can be used to understand football player performance. K-Means clustering helps identify groups of players with similar characteristics, while PCA provides a visual representation of the discovered groups.

## Project Structure
```text
FIFA20-Player-Analysis/
│
├── FIFA20_Player_Analysis.ipynb
└── README.md
```

## Author
**Gopi Chand Thumati**

GitHub: https://github.com/Gopi14318

**Project:** FIFA 20 Player Performance Analysis
