# 📊 Netflix Content Strategy Analysis

> *What should Netflix produce more of to stop losing US subscribers? A data-driven content audit.*

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

---

## 🎯 Business Problem

Netflix has experienced subscriber decline in the US market. Using catalog data covering 8,800+ titles, this project identifies **which content types, genres, ratings, and release patterns** are most likely to drive subscriber retention — and surfaces actionable recommendations for the content investment team.

---

## 🔑 Key Results

| Finding | Metric |
|---------|--------|
| Single-season TV show cancellation rate | **>60% of TV catalog** |
| Adult-rated content (TV-MA + R) share | **>36% of all titles** |
| US content share of total catalog | **~35%** |
| YoY content growth (2016–2019) | **explosive, then flattening** |
| Peak content-addition month | **January** |

**Top 5 Recommendations:**
1. Commit to 2–3 season minimums for high-engagement TV shows
2. Increase family/kids content by 15% (lowest-churn demographic)
3. Greenlight 10–15 US comedy series annually (underrepresented vs. demand)
4. Rebalance US vs. international content ratio for domestic audience alignment
5. Smooth release cadence to eliminate monthly "content deserts"

---

## 🛠 Tech Stack

- **Python 3.9** — Pandas, NumPy, SciPy
- **Visualization** — Plotly (interactive), Seaborn, Matplotlib
- **Environment** — Jupyter Notebook

---

## ▶️ How to Run

```bash
# 1. Clone the repo and install dependencies
pip install pandas numpy plotly seaborn matplotlib jupyter

# 2. Download the dataset
# https://www.kaggle.com/datasets/shivamb/netflix-movies-and-tv-shows
# Place netflix_titles.csv in this directory

# 3. Launch the notebook
jupyter notebook netflix_content_analysis.ipynb
```

---

## 📁 Dataset

- **Source:** [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-movies-and-tv-shows)
- **Size:** 8,807 titles
- **Fields:** title, type, director, cast, country, date_added, release_year, rating, duration, listed_in, description

---

## 📸 Visualizations

| Chart | Description |
|-------|-------------|
| `viz1_content_mix.png` | Movies vs TV Shows — overall split + year trend |
| `viz2_genres.png` | Top 15 genres by content type |
| `viz3_ratings.png` | Rating distribution + audience segment buckets |
| `viz4_countries.png` | Top 15 content-producing countries |
| `viz5_timing.png` | Monthly seasonality + YoY growth rate |
| `viz6_seasons.png` | TV show season depth distribution |

> 📷 *Screenshots will be added after running the notebook.*

---

## 👤 Author

**Vinayak Vemula** — MS Data Science, Montclair State University (GPA 3.8/4.0)  
[LinkedIn](https://www.linkedin.com/in/vinayak-vemula-ba3a26206/) · [GitHub](https://github.com/Vemula-Vinayak)
