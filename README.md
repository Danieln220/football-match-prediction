# ⚽ Football Match Outcome Prediction

Predicting football match outcomes (Home Win / Draw / Away Win) using Machine Learning on the 2024/2025 European football season.

> 🏆 **Built during a 2-day Data Analysis Hackathon at Developers Institute**

## 📌 Project Overview

This project was built as part of a data analysis hackathon at **Developers Institute**. It demonstrates a full data science workflow — from raw data to an interactive dashboard. We analyze 1,941 matches across the top 5 European leagues and the Champions League, build classification models to predict match outcomes, and visualize the results in Tableau.

**Leagues covered:** Premier League, La Liga, Bundesliga, Serie A, Ligue 1, UEFA Champions League

## 🗂️ Project Structure

```
├── Footballprediction.py                 # Main project file (all steps)
├── Hackaton.twb                          # Tableau dashboard workbook
├── football_data.csv                     # Local copy of the dataset
├── football_results_for_dashboard.csv    # Output file for Tableau dashboard
├── chart_01_outcome_distribution.png     # Match outcome bar chart
├── chart_02_outcomes_by_league.png       # Outcomes by league (stacked bar)
├── chart_03_goals_distribution.png       # Goals per match histogram
├── chart_04_home_vs_away_goals.png       # Home vs away box plot
├── chart_05_avg_goals_by_league.png      # Average goals by league
├── chart_06_correlation_heatmap.png      # Correlation heatmap
├── chart_07_halftime_vs_fulltime.png     # Halftime leader vs final result
├── chart_08_scaling_comparison.png       # Before vs after StandardScaler
├── chart_09_model_comparison.png         # Decision Tree vs Random Forest
├── chart_10_confusion_matrix.png         # Confusion matrix heatmap
├── chart_11_feature_importance.png       # Top 10 feature importance
└── README.md
```

## 🔧 Tools & Technologies

- **Python** — main programming language
- **Pandas & NumPy** — data loading, manipulation, and analysis
- **Matplotlib & Seaborn** — data visualizations (11 charts)
- **Scikit-learn** — preprocessing, model training, and evaluation
- **Tableau Public** — interactive dashboard

## 📊 Workflow

### Step 1: Load Data
Loaded 1,941 matches from a public dataset hosted on GitHub. Checked for missing values and explored the data structure (23 columns).

### Step 2: Exploratory Data Analysis (EDA)
- Analyzed match outcome distribution (Home Win, Away Win, Draw)
- Compared outcomes across leagues
- Examined goals per match distribution
- Measured home advantage through home vs away goals
- Built a correlation heatmap to understand feature relationships
- Investigated how halftime scores relate to final outcomes

### Step 3: Preprocessing & Feature Engineering
- Removed columns that leak the outcome (final scores, goal difference, points)
- Handled missing values
- Encoded categorical variables (team names, leagues) using LabelEncoder
- Created new features from halftime data
- Applied StandardScaler to normalize all features
- Split data 80% training / 20% testing

### Step 4: Machine Learning Models
Trained and compared two classification models:

| Model | Accuracy |
|-------|----------|
| Decision Tree | ~51% |
| Random Forest | ~58% |

### Step 5: Evaluation
- Classification report (precision, recall, F1-score per outcome)
- Confusion matrix showing prediction patterns
- Feature importance analysis

## 📈 Key Findings

- **Model accuracy: ~58%** — significantly above the 33% random baseline
- **Home Wins** are easiest to predict (strongest pattern in the data)
- **Draws** are hardest to predict (no strong distinguishing features)
- **Halftime score** is the most important feature for prediction
- **Home advantage** is real — home teams score more goals on average
- Even professional betting companies rarely exceed 55-60% on three-way prediction

## 🚀 How to Run

### Prerequisites
```
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run the project
```
python Footballprediction.py
```

This will:
1. Load the dataset from GitHub
2. Run the full EDA with 7 visualizations
3. Preprocess and scale the data
4. Train and evaluate both ML models
5. Save 11 chart PNG files
6. Export `football_results_for_dashboard.csv` for Tableau

## 📊 Dashboard

The Tableau dashboard includes:
- Prediction accuracy (pie chart)
- Accuracy breakdown by league
- Confusion matrix (actual vs predicted outcomes)
- Match outcome distribution by league

## 📁 Dataset

**Source:** [Football Matches 2024/2025 - Kaggle](https://www.kaggle.com/datasets/tarekmasryo/football-matches-20242025-top-5-leagues)

**Author:** Tarek Masryo

**Contains:** 1,941 matches, 23 columns including competition info, teams, scores, referees, and derived features.

## 💡 Future Improvements

Due to the hackathon's 2-day time constraint, there are several features and improvements we would like to add given more time:

- Add team form (results from last 5 matches)
- Include player injury data
- Add head-to-head history between teams
- Use a larger dataset spanning multiple seasons
- Try advanced models like XGBoost or Gradient Boosting
- Add more feature engineering (e.g. days of rest between matches, home/away streak)
- Hyperparameter tuning to optimize model performance
