# 🛒 Superstore Sales — Data Science Final Project

A data science project analysing the **Superstore** retail sales dataset, covering exploratory data analysis (EDA) and decision tree classification.

---

## 📁 Project Structure

```
Final Project Data Science/
├── superstore_final_dataset-origin.csv          # Raw dataset (9 800 records × 18 columns)
├── superstore-sales-eda-shared (3).ipynb        # Exploratory Data Analysis
├── Training and Test Decision tree (final).ipynb # Decision Tree model training & evaluation
└── summary_conclusion.ipynb                     # Summary & consolidated conclusions
```

---

## 📊 Dataset

| Property | Value |
|----------|-------|
| **File** | `superstore_final_dataset-origin.csv` |
| **Records** | 9 800 rows |
| **Columns** | 18 features |
| **Encoding** | Latin-1 |
| **Missing data** | 11 rows with missing `Postal_Code` |

Key columns: `Order_Date`, `Ship_Date`, `Ship_Mode`, `Segment`, `Region`, `Category`, `Sub_Category`, `Sales`, `Postal_Code`, etc.

---

## 📓 Notebooks

### 1. Exploratory Data Analysis (`superstore-sales-eda-shared (3).ipynb`)
Investigates the distribution and patterns within the dataset:

- Sales by **Category** and **Sub-Category**
- **Customer Segment** distribution (Consumer 52 %, Corporate 30 %, Home Office 18 %)
- **Regional** sales patterns
- **Ship Mode** frequency analysis
- City-level order volume

### 2. Decision Tree Classification (`Training and Test Decision tree (final).ipynb`)
Trains and evaluates a Decision Tree model to predict the **Region** of an order:

- **Algorithm**: `DecisionTreeClassifier` (`criterion='entropy'`, `max_depth=3`)
- **Train / Test split**: 80 % / 20 % (`random_state=42`)
- **Test Accuracy**: ≈ **98.9 %**
- **Key Feature**: `Postal_Code` (importance = 1.0)

### 3. Summary & Conclusion (`summary_conclusion.ipynb`)
Consolidates the key findings from both notebooks into a single report with charts, a classification report, confusion matrix, and feature importance analysis.

---

## 🔑 Key Findings

| Dimension | Finding |
|-----------|---------|
| **Sales** | Avg. order value ≈ $230.77; highly right-skewed (max ≈ $22 638) |
| **Category** | *Office Supplies* leads in volume; *Technology* leads in avg. order value |
| **Sub-Category** | *Binders* (1 492) and *Paper* (1 338) are most ordered |
| **Segment** | *Consumer* is the largest segment (52 %) |
| **Region** | *West* has the most orders; *South* has the highest avg. order value |
| **Ship Mode** | *Standard Class* used for ~60 % of all orders |
| **ML Model** | Postal Code alone predicts Region with ≈ 98.9 % accuracy |

---

## ⚙️ Requirements

Install dependencies via pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tabulate
```

**Python version**: 3.12+

---

## 🚀 Getting Started

1. Clone or download this repository.
2. Place `superstore_final_dataset-origin.csv` in the project root.
3. Open and run the notebooks **in order**:
   1. `superstore-sales-eda-shared (3).ipynb`
   2. `Training and Test Decision tree (final).ipynb`
   3. `summary_conclusion.ipynb`

---

## 📌 Conclusions

- **U.S. Postal Codes are a near-perfect proxy for Region** — a shallow Decision Tree (`max_depth=3`) achieves ≈ 98.9 % accuracy using only `Postal_Code`.
- **Office Supplies drive volume; Technology drives revenue** — businesses should tailor strategies per category.
- **The West region** is the most active market by order count; the **South** offers higher avg. order value.
- **Standard Class shipping dominates** (~60 %), presenting an opportunity for premium shipping up-sell.
