# Comprehensive Developer Ecosystem Analysis

A complete data science workflow (IBM Data Science Professional Certificate coursework) that analyzes the developer job market and programming language ecosystem — from data collection through to a final analytical report, *[CompreheNsiveDeveloperEcosystemAnalysis.pdf](CompreheNsiveDeveloperEcosystemAnalysis.pdf)*.

Job posting data and programming language popularity data are collected via REST APIs and web scraping, then taken through the full data science lifecycle: wrangling, exploratory data analysis, and multi-chart visualization.

## Pipeline

The notebooks are numbered in execution order, grouped by stage:

### 1. Data Collection
| Notebook | Description |
|---|---|
| `01-PY0101EN-5 3_Requests_HTTP.ipynb` | HTTP requests fundamentals with the `requests` library |
| `02-Collecting_job_data_using_APIs-Lab.ipynb` | Collect developer job posting data via REST API → `02-job-postings.xlsx`, `02-job-postings-skills.xlsx` |
| `03-Web-Scraping-Review-Lab.ipynb` | Web scraping fundamentals |
| `04-Web-Scraping-Lab.ipynb` | Scrape popular programming language data → `04-popular-languages.xlsx` |

### 2. Data Wrangling
| Notebook | Description |
|---|---|
| `05-M1ExploreDataSet-lab_V2.ipynb` | Initial dataset exploration |
| `06-Finding Duplicates_v2.ipynb` / `07-Removing Duplicates_v2.ipynb` | Identify and remove duplicate records |
| `08-Finding Missing Values.ipynb` / `09-Imput Missing Values.ipynb` | Identify and impute missing values |
| `10-Normalizing Data.ipynb` | Normalize numerical features |
| `11-M2DataWrangling-lab-v2.ipynb` | Consolidated data wrangling lab |

### 3. Exploratory Data Analysis
| Notebook | Description |
|---|---|
| `12-Exploratory Data Analysis.ipynb` | General EDA |
| `13-Finding How The Data is Distributed.ipynb` | Distribution analysis |
| `14-Finding Outliers.ipynb` | Outlier detection |
| `15-Finding Correlation.ipynb` | Correlation analysis between features |

### 4. Data Visualization
| Notebook | Chart type |
|---|---|
| `16-Data Visualization.ipynb` | Overview |
| `17-Data Visualization - Histogram.ipynb` | Histogram |
| `18-Box Plot.ipynb` | Box plot |
| `19-Scatter Plot.ipynb` | Scatter plot |
| `20-Bubble Plots.ipynb` | Bubble plot |
| `21-Pie Charts.ipynb` | Pie chart |
| `22-Stacked Charts.ipynb` | Stacked chart |
| `23-Line Charts.ipynb` | Line chart |
| `24-Bar Charts.ipynb` | Bar chart |

### 5. Final Analysis
| File | Description |
|---|---|
| `25.ipynb` | Final consolidated analysis notebook |
| `CompreheNsiveDeveloperEcosystemAnalysis.pdf` | Final written report |

## Installation

Requires Python 3.8+ and Jupyter.

```bash
git clone https://github.com/lhy4290/Comprehensive-Developer-Ecosystem-Analysis.git
cd Comprehensive-Developer-Ecosystem-Analysis

python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install pandas numpy matplotlib seaborn requests beautifulsoup4 openpyxl jupyter
```

## Usage

Launch Jupyter and run the notebooks in numeric order — each stage builds on the output of the previous one (e.g. the wrangling notebooks consume `02-job-postings.xlsx` and `04-popular-languages.xlsx` produced by the data collection stage):

```bash
jupyter notebook
```

Open notebooks `01` through `25` in order. Data files (`.xlsx`) produced by earlier notebooks are read by later ones in the same directory, so run them sequentially rather than out of order.

## Tech Stack

Python, Pandas, REST API, Web Scraping (BeautifulSoup), Matplotlib, Seaborn, Jupyter Notebook
