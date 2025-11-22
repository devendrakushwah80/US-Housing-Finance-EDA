## 🧠 My Journey

When I started working with this dataset, I thought it would be simple:
“Load data → run .describe() → plot graphs → done.”

But the dataset humbled me.

---


### 🔥 Mistake 1: Applying `.mean()` on object columns  
I kept running `.mean()` on string columns like *state*, and pandas kept giving confusing messages like:

```
<bound method Series.mean of ...>
```

I spent 10 minutes thinking my pandas was broken 😭

**Learning:**  
Objects cannot have mathematical means — only numeric columns can.

---

### 🔥 Mistake 2: Thinking `.hist()` = Full EDA  
I thought:

```python
df['pop'].hist()
```

was “big analysis”.

But later I learned EDA actually includes:

✔ Distribution  
✔ Correlation  
✔ Missing values  
✔ Outliers  
✔ Categorical analysis  
✔ Numerical summary  
✔ Geographic trends  

This dataset had 80 columns, many with missing values — so real cleaning was needed.

---

### 🔥 Mistake 3: Fighting with `.info()` truncation  
Pandas was only showing the first few columns and I thought the dataset was messed up.

Later I discovered:

```python
pd.set_option('display.max_columns', None)
```

After that — boom — all columns visible.  
Finally, the dataset made sense.

---

## 🧼 Data Cleaning Performed

✔ Removed unused columns (e.g., `BLOCKID` was fully null)  
✔ Checked for missing values  
✔ Converted datatypes where needed  
✔ Handled numerical ranges & outliers  
✔ Verified population consistency (`pop = male_pop + female_pop`)  
✔ Cleaned categorical fields (state, place, type)  
✔ Ensured no duplicated rows  

---

## 📈 EDA Performed

### ▶️ 1. Summary Statistics
Generated:

- mean, median, mode  
- variance  
- standard deviation  
- percentiles  
- distribution of rent, population, income  
- summary of mortgage, home equity & debt fields  

### ▶️ 2. Visualisations (Described Only)

✔ Histogram of population distribution  
✔ Histogram of home rent values  
✔ Boxplots for outliers  
✔ Correlation heatmap  
✔ Bar chart: population per state  
✔ Scatterplots:  
  - latitude vs population  
  - income vs rent  

### ▶️ 3. Insights Extracted

🟢 High population states: California, Texas, New York, Florida  
🟢 Home ownership (`pct_own`) increases with higher median age  
🟢 Rent has strong correlation with income  
🟢 Mortgage & Home Equity show long-tail distribution  
🟢 Some states have extremely high land area (`ALand`)  
🟢 Married population strongly relates to home ownership probability  

---

## 📦 Project Structure

```
US-Mortgage-Rent-Statistics-EDA/
│
├── us_acs_mortgage_rent_eda.ipynb   # Full EDA notebook
├── README.md                        # Project documentation (this file)
├── requirements.txt                 # Required Python packages
└── dataset/                         # (Optional) Store dataset here
```

---

## 🛠 Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  
