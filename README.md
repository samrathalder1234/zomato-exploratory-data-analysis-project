# 🍽️ Zomato Data Analysis Project Using Python | Complete EDA Project

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

An end-to-end **Exploratory Data Analysis (EDA)** of Zomato restaurant data using Python and Jupyter Notebook. The project cleans the raw data, then answers **10 business questions** about customer preferences, ratings, voting patterns, ordering behaviour and spending trends.

---

## 📑 Table of Contents

1. [Business Statement](#-business-statement)
2. [Business Questions](#-business-questions)
3. [Dataset](#-dataset)
4. [Tools and Libraries](#-tools-and-libraries)
5. [Data Cleaning](#-data-cleaning)
6. [Analysis and Results](#-analysis-and-results)
7. [Key Insights](#-key-insights)
8. [Business Recommendations](#-business-recommendations)
9. [Limitations](#-limitations)
10. [How to Run](#-how-to-run)
11. [Project Structure](#-project-structure)
12. [Future Improvements](#-future-improvements)
13. [Author](#-author)

---

## 🎯 Business Statement

The objective of this project is to analyse Zomato restaurant data to understand customer preferences, restaurant ratings, voting patterns, ordering behaviour and spending trends.

The project involves data cleaning and Exploratory Data Analysis (EDA) to answer key business questions, identify patterns and generate meaningful insights that support better business decisions.

---

## ❓ Business Questions

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. What type of restaurant do the majority of customers order from?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Which order mode, online or offline, gets better ratings?
10. Which restaurant types have more offline-ordering records?

---

## 📊 Dataset

The dataset (`zomato_data.csv`) contains **148 restaurant records** and **7 columns**.

| Column | Description |
|---|---|
| `Restaurant Name` | Name of the restaurant (145 unique names) |
| `Online_Order` | Whether the restaurant accepts online orders (Yes / No) |
| `Book_Table` | Whether table booking is available (Yes / No) |
| `Rate` | Customer rating, originally text such as `4.1/5` |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two people |
| `Listed_In(Type)` | Restaurant type: Buffet, Cafes, Dining or Other |

---

## 🛠️ Tools and Libraries

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Jupyter Notebook | Development environment |
| pandas | Data loading, cleaning, grouping and pivot tables |
| NumPy | Numerical operations |
| Matplotlib | Pie, bar, scatter and histogram charts |
| Seaborn | Count plot, box plot and heatmap |

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("zomato_data.csv")
```

---

## 🧹 Data Cleaning

Four cleaning steps were carried out before the analysis:

1. **Converted the `Rate` column to numeric.** Values like `4.1/5` were split on `/` and converted to floats.
2. **Standardised column names** by converting them to lowercase.
3. **Renamed the cost column** from `approx_cost(for two people)` to `approx_cost`.
4. **Checked for missing values and duplicates.** Result: 0 missing values and 0 duplicate rows.

> **Note:** The restaurant "Onesta" appears twice under two different restaurant types, so it is not flagged as a duplicate row (145 unique names across 148 records).

---

## 🔍 Analysis and Results

### Q1. Votes by restaurant type

| Restaurant type | Total votes |
|---|---|
| Dining | 20,363 |
| Other | 9,367 |
| Cafes | 6,434 |
| Buffet | 3,028 |

**Insight:** Dining restaurants receive by far the most votes, more than double the next category.

### Q2. Restaurants offering table booking

Only **8 of 148 restaurants (about 5%)** offer table booking.

![Table booking pie chart](images/q2_pie.png)

### Q3. Top 5 restaurants by votes

| Restaurant | Votes |
|---|---|
| Empire Restaurant | 4,884 |
| Meghana Foods | 4,401 |
| Onesta | 2,556 |
| Onesta (second listing) | 2,556 |
| Kabab Magic | 1,720 |

![Top 5 restaurants bar chart](images/q3_bar.png)

**Insight:** Onesta appears twice because it is listed under two types, so only four distinct restaurants are in the top five.

### Q4. Relationship between ratings and votes

![Ratings vs votes scatter plot](images/q4_scatter.png)

**Insight:** There is a weak positive pattern. Restaurants rated below about 3.5 almost always have very few votes, while those with the most votes (above 1,500) are all rated 4.1 or higher. Many highly rated restaurants still have few votes, so a high rating does not guarantee high engagement.

### Q5. Average rating by restaurant type

| Restaurant type | Average rating |
|---|---|
| Other | 3.91 |
| Buffet | 3.84 |
| Cafes | 3.77 |
| Dining | 3.57 |

**Insight:** Dining gets the most votes but has the lowest average rating.

### Q6. Restaurant type customers order from most

![Count plot by restaurant type](images/q6_count.png)

**Insight:** Dining dominates with 110 of 148 records (Cafes 23, Other 8, Buffet 7). This is based on the number of listings per type, not individual order counts.

### Q7. Most common ratings

![Rating distribution histogram](images/q7_hist.png)

**Insight:** Ratings are roughly bell-shaped, peaking around 3.8 to 4.0. The single most frequent rating is 3.8 (19 restaurants). Most restaurants fall between 3.2 and 4.2.

### Q8. Average cost for two by restaurant type

| Restaurant type | Average cost for two |
|---|---|
| Buffet | 671 |
| Other | 669 |
| Cafes | 546 |
| Dining | 357 |

**Insight:** Buffet is the most expensive on average, and Dining is the most affordable.

### Q9. Online vs offline ratings

| Order mode | Average rating |
|---|---|
| Online | 3.86 |
| Offline | 3.49 |

![Box plot of ratings by order mode](images/q9_box.png)

**Insight:** Restaurants that accept online orders are rated clearly higher.

### Q10. Offline-ordering records by restaurant type

| Restaurant type | Offline | Online |
|---|---|---|
| Dining | 77 | 33 |
| Cafes | 8 | 15 |
| Buffet | 3 | 4 |
| Other | 2 | 6 |

![Heatmap of restaurant type and order mode](images/q10_heat.png)

**Insight:** Dining is the only type where offline ordering dominates. Cafes, Buffet and Other lean towards online.

---

## 💡 Key Insights

- **Dining leads in volume and votes** (110 listings, 20,363 votes) but has the **lowest average rating** (3.57).
- **Online-ordering restaurants are rated higher** than offline ones (3.86 vs 3.49).
- **Table booking is rare**: only about 5% of restaurants offer it.
- **Buffet and Other are the priciest types**, while Dining is the cheapest at about 357 for two.
- **Higher-rated restaurants tend to attract more votes**, but the relationship is weak.
- **Most ratings fall between 3.2 and 4.2**, peaking around 3.8 to 4.0.

---

## 📈 Business Recommendations

- **Dining restaurants** should consider adding online ordering, since online-enabled restaurants earn better ratings and most Dining records are still offline.
- **Dining restaurants** have the biggest audience but the lowest ratings, so improving service quality has the largest potential payoff.
- **Table booking** could be a differentiator, since very few restaurants offer it.
- **Pricing** can be benchmarked by type, with Buffet and Other positioned as premium and Dining as value.

---

## ⚠️ Limitations

- The dataset is small (148 records), so findings may not generalise.
- "Onesta" is listed twice under different types, which slightly affects top-5 and type-level counts.
- The analysis shows associations, not causes. For example, online ordering being linked to better ratings does not prove it causes them.
- No correlation coefficient was calculated for ratings vs votes, so Q4 relies on visual inspection.
- Q6 counts restaurant listings per type, not actual orders.

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install the required libraries**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Make sure `zomato_data.csv` is in the same folder as the notebook.**

4. **Launch Jupyter Notebook and open the project file**
   ```bash
   jupyter notebook
   ```
   Open `Zomato_EDA_Project.ipynb` and run all cells (**Kernel → Restart & Run All**).

---

## 📁 Project Structure

```
├── Zomato_EDA_Project.ipynb   # Main analysis notebook
├── zomato_data.csv            # Dataset
├── images/                    # Charts used in this README
└── README.md                  # Project documentation
```

---

## 🔮 Future Improvements

- Calculate the correlation coefficient between ratings and votes to quantify Q4.
- Handle the duplicate-name restaurants (such as Onesta) explicitly.
- Add a larger dataset covering more cities, cuisines and locations.
- Build an interactive dashboard (Power BI, Tableau or Streamlit) from these findings.
- Add statistical tests to check whether the online vs offline rating gap is significant.

---

## 👤 Author

**Your Name**
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)

⭐ If you found this project useful, consider giving the repository a star!
