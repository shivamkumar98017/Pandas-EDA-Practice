<p align="center">
  <img src="https://pandas.pydata.org/static/img/pandas.svg" alt="pandas" width="280">
</p>

<h1 align="center">Pandas EDA Practice</h1>

<p align="center">
  <b>A structured, hands-on repository to master Pandas for Data Analysis & Exploratory Data Analysis</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-success" alt="Level">
  <img src="https://img.shields.io/badge/Step-05%20of%2005-blueviolet" alt="Step">
</p>

---

### 📚 Recommended Learning Path

Follow this exact sequence for the best results:

| Step | Repository | Focus |
|:----:|------------|-------|
| 01 | [Python Essentials](https://github.com/shivamkumar98017/Python-Essential) | Core Python fundamentals |
| 02 | [Python for AI/ML Foundations](https://github.com/shivamkumar98017/py-aiml-foundations) | Intermediate + Advanced Python |
| 03 | [SQL Practice](https://github.com/shivamkumar98017/SQL) | Analytical SQL queries |
| 04 | [NumPy Playground](https://github.com/shivamkumar98017/numpy-playground) | Numerical computing with NumPy |
| **05** | **[Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice)** ← **You are here** | Data Analysis & Exploratory Data Analysis |

> This is the final step of the foundation track. After this, you are ready for Machine Learning projects.

> **Note:** Some concepts that are intentionally not covered in this repository are explained in detail in the next repositories of this learning series. Follow the Recommended Learning Path above so you don’t have to re-learn the same topics.

---

## Overview

This repository takes you from **core Pandas concepts** to practical data cleaning, analysis, and a complete case study through carefully sequenced Jupyter notebooks.

The goal is to build the exact skills required for:
- Real-world data preprocessing
- Machine Learning feature preparation
- Strong analytical thinking with tabular data
- End-to-end Exploratory Data Analysis

Emphasis is placed on **clarity, systematic progression, and independent practice**.

---

## Learning Objectives

By completing this repository, you will be able to:

- Create and manipulate Pandas `Series` and `DataFrame` confidently
- Load, inspect, and understand tabular data from CSV files
- Perform precise row & column selection using `loc` and `iloc`
- Filter datasets based on multiple conditions
- Detect and handle missing values effectively
- Clean and transform string data (strip, normalize whitespace, etc.)
- Detect and remove duplicate rows (full & subset-based)
- Apply cleaning and transformation techniques
- Perform GroupBy operations and meaningful aggregations
- Complete a full EDA case study from raw data to insights

---

## Topics Covered

| # | Notebook | Focus Area |
|---|----------|------------|
| 01 | `01_Series.ipynb` | Creating & manipulating Series |
| 02 | `02_DataFrame.ipynb` | Core DataFrame operations |
| 03 | `03_csv_basics.ipynb` | Reading & exploring CSV data |
| 04 | `04_loc_and_iloc.ipynb` | Label-based & integer-based selection |
| 05 | `05_Practice_0_1.ipynb` | Filtering & selection practice |
| 06 | `06_Practice_0_2.ipynb` | Transformation practice |
| 07 | `07_practice_03.ipynb` | Intermediate exercises |
| 08 | `08_Dealing_with_missing_data.ipynb` | Handling null values |
| 09 | `09_Practice_04.ipynb` | Cleaning practice |
| 10 | `10_Practice_05.ipynb` | Analytical practice |
| 11 | `11_Practice_06.ipynb` | GroupBy & Aggregation |
| 12 | `12_Practice_07.ipynb` | Duplicates + String Cleaning |
| 13 | `13_Case_Study.ipynb` | End-to-end EDA Case Study |

---

## How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/shivamkumar98017/Pandas-EDA-Practice.git
   cd Pandas-EDA-Practice
   ```

2. Open the notebooks **in sequential order** using Google Colab or Jupyter Notebook.

3. Run every cell carefully and experiment by modifying the code.

4. Attempt the practice notebooks independently to reinforce learning.

5. Finish with the **Case Study** notebook to apply everything together.

> Tip: You can also open any notebook directly in Colab by clicking the badge on GitHub.

---

## Prerequisites

- Basic Python (variables, lists, dictionaries, functions, loops)
- Familiarity with Jupyter Notebook or Google Colab

> Recommended: Complete **Python Essentials** → **Python for AI/ML Foundations** → **SQL** → **NumPy Playground** first.

---

## Tech Stack

- **Python 3**
- **Pandas**
- **Jupyter Notebook / Google Colab**

---

## Why This Repository Matters

Exploratory Data Analysis is one of the most important skills in any data or ML role. This repository demonstrates consistent, deliberate practice of the exact techniques used in real projects and academic work.

A reviewer can clearly observe:
- Structured learning instead of random tutorials
- Strong focus on data cleaning and selection (the most used skills)
- Multiple independent practice notebooks
- A complete end-to-end case study that ties all concepts together

---

## Learning Map

```mermaid
flowchart TD
 A["Series & DataFrames"] --> B["Load & Inspect Data"]
 B --> C["Selection & Filtering"]
 C --> D["Missing Values"]
 D --> E["Cleaning & Transformation"]
 E --> F["Sorting, Ranking & Duplicates"]
 F --> G["GroupBy & Aggregation"]
 G --> H["EDA Case Study"]
```

## What I Practised & Learned

I used student, expense, product, sales, and employee datasets to practise moving from raw tables to more useful analysis. The notebooks include selecting and filtering records, creating calculated columns, checking missing values, cleaning text, converting dates, finding duplicates, sorting and ranking records, and applying grouped summaries. In the case-study work, I also examined duplicate order IDs and compared ways to identify and remove repeated records.

**What I understood:** Data cleaning decisions depend on what a row represents. A repeated order ID may indicate a duplicate record, but it is important to inspect the rows before deleting anything. Similarly, missing values should be counted and understood before choosing how to handle them. I learned to inspect a DataFrame with methods such as `info()` and `isna().sum()`, make a targeted change, and then inspect the result again.

**What challenged me:** Avoiding the temptation to clean data blindly. Removing duplicates using the wrong subset can discard valid records, and converting dates or text without checking the original format can introduce errors. The practice helped me see EDA as an iterative process: inspect, ask a question, transform carefully, and verify whether the result still makes sense.

## Author

<p align="center">
  <img src="https://avatars.githubusercontent.com/u/318993960?v=4" width="120" height="120" style="border-radius: 50%; border: 3px solid #e1e4e8;" alt="Shivam Kumar"/>
</p>

<p align="center">
  <b>Shivam Kumar</b><br>
  AI/ML Engineer • Cybersecurity Enthusiast<br>
  Motihari, Bihar
</p>

<p align="center">
  <a href="https://github.com/shivamkumar98017">GitHub</a> •
  <a href="https://www.instagram.com/shivamkumar98017/">Instagram</a> •
  <a href="https://www.linkedin.com/in/shivam-kumar-b24677431/">LinkedIn</a> •
  <a href="https://x.com/shivamk344007">X</a> •
  <a href="mailto:shivamk34442@gmail.com">Email</a>
</p>


## Recommended Analysis Workflow

Use the notebooks as a repeatable data-analysis workflow:

1. **Inspect:** understand dimensions, column names, data types, and sample records.
2. **Select:** practise label-based and position-based indexing and conditional filtering.
3. **Clean:** inspect missing values, duplicates, and inconsistent text.
4. **Transform:** create derived columns and apply string or data-type operations.
5. **Summarize:** use GroupBy and aggregations to answer questions about the data.
6. **Communicate:** explain the main findings from the case study in clear language.

### Good Habits

- Keep the original data unchanged when experimenting with transformations.
- Check missing-value counts before and after cleaning.
- Validate row counts and data types after important operations.
- Prefer clear, reproducible notebook cells over unexplained one-line solutions.

### Next Step

After strengthening data cleaning and EDA, continue to [Feature Engineering](https://github.com/shivamkumar98017/Feature-Engineering) to create and evaluate model-ready features.
