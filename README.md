
---

# 📊 Exploratory Data Analysis (EDA) on Students Performance Dataset

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the **[Students Performance in Exams dataset](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)** using **Pandas, NumPy, Matplotlib, and Seaborn**.

The goal is to explore the dataset, clean it if needed, and generate insights through **sorting, filtering, grouping, masking, splicing, transformations, queries, and visualizations**.

Additionally, a second dataset (**Movie Dataset**) was briefly analyzed to demonstrate handling **datetime operations** and visualizing movie releases by year and month.

---

## ⚙️ Technologies Used

* **Python 3**
* **Pandas** – Data handling & cleaning
* **NumPy** – Numerical operations
* **Matplotlib** – Visualization
* **Seaborn** – Advanced visualization

---

## 📂 Dataset Information

### Students Performance Dataset

* **Features include:**

  * Gender
  * Race/Ethnicity
  * Parental Level of Education
  * Lunch Type
  * Test Preparation Course
  * Math Score, Reading Score, Writing Score

### Movie Dataset

* Used to practice **datetime transformations**
* Extracted **release year** and **release month** for analysis

---

## 🔑 Key Operations Performed

✔️ **Data Exploration** – `.head()`, `.info()`, `.describe()`
✔️ **Sorting** – Find top/bottom student scores
✔️ **Filtering** – Extract students with high/low exam scores
✔️ **Grouping & Aggregation** – Compare performance by gender & parental education
✔️ **Transformations** – Percentiles, Z-scores
✔️ **Querying** – Complex conditions using `.query()`
✔️ **Masking** – Compare math vs reading performance
✔️ **Splicing** – Row/column slicing with `.iloc[]`
✔️ **Apply** – Custom statistical functions
✔️ **Visualization** – Histograms, Bar charts, Pie charts

---

## 📊 Visualizations

* **Histograms** – Distribution of exam scores
* **Bar Charts** – Counts of categorical features (gender, parental education, ethnicity)
* **Pie Charts** – Gender distribution
* **Movie Dataset Charts** – Movies released per month

---

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/itsnouf/eda-students-performance.git
   cd Exploratory-Data-Analysis-EDA-on-Students-Performance-Dataset
   ```
2. Install dependencies (if not already installed):

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Run the Python script:

   ```bash
   python EDA.onStudentsPerformanceDataset.py
   ```

---

## 📈 Example Insights

* Female students performed slightly better in **reading and writing**, while male students performed slightly better in **math**.
* Students who completed the **test preparation course** showed higher average scores.
* A significant difference in performance exists across **parental education levels**.
* Movie dataset analysis revealed trends in **release months and years**.

---

## 📝 Author

👤 **Nouf Almutiri**

* GitHub: [itsnouf](https://github.com/itsnouf)

---

