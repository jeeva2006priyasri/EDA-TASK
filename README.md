# EDA-TASK# Superstore Sales Analysis

Exploratory data analysis of the Sample Superstore dataset, performed in a Jupyter/Google Colab notebook. The analysis covers data cleaning, delivery-time calculation, sales trends by category, and the relationship between discounts and profit.

## 📁 Project Contents

- `Analysis_Colab.ipynb` — main notebook with all analysis and visualizations
- `samplesuperstore sample data.csv` — dataset used in the notebook (not included in this repo; see [Dataset](#-dataset))

## 📊 Overview

The notebook walks through a standard EDA workflow:

1. **Data loading & inspection** — load the CSV, check shape, dtypes, and summary statistics
2. **Data cleaning** — convert `Order Date` and `Ship Date` to datetime
3. **Feature engineering** — compute `Delivery Days` (Ship Date − Order Date)
4. **Missing value check** — verify data completeness
5. **Sales analysis** — total sales aggregated by product category
6. **Visualizations**:
   - Bar chart of total sales by category
   - Histogram of sales distribution
   - Bar plot of profit by category
   - Box plot of overall profit distribution
   - Box plot of profit variation across categories
   - Scatter plot of discount vs. profit

## 🛠️ Tech Stack

- Python 3
- [pandas](https://pandas.pydata.org/) — data manipulation
- [numpy](https://numpy.org/) — numerical operations
- [matplotlib](https://matplotlib.org/) — plotting
- [seaborn](https://seaborn.pydata.org/) — statistical visualizations

## 📦 Dataset

The notebook expects a CSV named `samplesuperstore sample data.csv` (a version of the popular "Sample Superstore" retail dataset), containing columns such as:

- `Order Date`, `Ship Date`
- `Category`, `Sub-Category`
- `Sales`, `Profit`, `Discount`

Place the dataset in the project root, or update the file path in the notebook's second cell to match your setup.

> **Note:** The notebook was originally written for Google Colab and includes a `drive.mount()` step. If running locally or on another platform, remove/skip that cell and adjust the CSV path accordingly.

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Add the dataset
Place `samplesuperstore sample data.csv` in the project root (or update the path in the notebook).

### 4. Run the notebook
```bash
jupyter notebook Analysis_Colab.ipynb
```
Or open it directly in [Google Colab](https://colab.research.google.com/).

## 📈 Key Insights

Run the notebook to explore:
- Which product categories drive the most sales and profit
- How profit is distributed across the business
- Whether higher discounts correlate with lower profit

## 📄 License

Feel free to add a license of your choice (e.g., MIT) if you plan to share this publicly.
