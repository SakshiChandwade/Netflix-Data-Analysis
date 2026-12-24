# 🎬 Netflix Data Analysis & Manipulation

An end-to-end **Exploratory Data Analysis (EDA)** and **Data Manipulation** project exploring Netflix Movies and TV Shows using **Python**, **Pandas**, **Seaborn**, and **Matplotlib**. This project cleans raw streaming metadata, engineers analytical features, and uncovers trends in release patterns, content ratings, and genre distributions.

---

## 📂 Repository Structure

```text
Netflix-Data-Analysis/
│
├── Netflix_Data_Analysis.ipynb   # Main EDA, feature categorization, and visualization notebook
├── DATA_MANIPULATION.ipynb       # Step-by-step data cleaning, filtering, and transformation practice
├── Netflix_row_data.csv          # Raw dataset containing Netflix titles, release dates, ratings & genres
└── README.md                     # Project documentation
```

---

## 🎯 Project Objectives

1. **Data Cleaning & Preprocessing:** Resolve corrupted date entries, handle missing/duplicate records, and remove irrelevant columns (`Overview`, `Poster_Url`).
2. **Feature Engineering:** Extract release years from timestamps and bin continuous `Vote_Average` scores into interpretable popularity tiers (`not_popular`, `below_avg`, `average`, `popular`).
3. **Genre Decomposition:** Split and explode multi-genre strings so individual genres can be accurately counted and compared.
4. **Visual Storytelling:** Build statistical charts to examine content growth over time, audience rating distributions, and top-performing genres.

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3.x
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / Google Colab

---

## 🔄 Data Cleaning & Transformation Workflow

* **Date Parsing & Year Extraction:** Converted `Release_Date` strings (`%d-%m-%Y`) into `datetime64` objects using `pd.to_datetime(..., dayfirst=True, errors='coerce')`, removed malformed rows, and extracted the release year (`.dt.year`).
* **Dimensionality Reduction:** Dropped high-text/non-analytical columns (`Overview`, `Poster_Url`) to streamline analysis.
* **Quantile-Based Binning (`pd.cut`):** Categorized `Vote_Average` into four quartile-based tiers:
  * `not_popular` (Min to 25th percentile)
  * `below_avg` (25th to 50th percentile)
  * `average` (50th to 75th percentile)
  * `popular` (75th percentile to Max)
* **String Splitting & Normalization:** Separated comma-delimited `Genre` entries to analyze single-genre frequencies accurately.

---

## 📊 Key Visualizations & Insights

* **Content Release Trends:** Histograms and time-series distributions reveal a sharp surge in Netflix content releases after **2015**, peaking in recent years.
* **Dominant Genres:** **Drama**, **Comedy**, and **Action/Thriller** consistently account for the largest share of titles on the platform.
* **Popularity & Vote Distributions:** Categorical plots (`countplot` and `boxplot`) highlight how `Vote_Count` and `Popularity` skew heavily toward top-tier (`popular`) releases.

---

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Netflix-Data-Analysis
   ```
2. **Install required libraries:**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook Netflix_Data_Analysis.ipynb
   ```

---

## 👩‍💻 Author

**Sakshi Chandwade**  
*Data Science & AI/ML Enthusiast*  
🔗 GitHub: [@SakshiChandwade](https://github.com/SakshiChandwade)
