# 📚 Amazon Bestselling Books Analysis

An exploratory data analysis project using Python and Power BI to understand Amazon's bestselling books from 2009 to 2019.

## 📊 Project Overview

This project explores book ratings, reviews, prices and genres using Python. An interactive Power BI dashboard presents the key findings.

### Dataset Information

- **Total Records:** 550
- **Time Period:** 2009–2019
- **Columns:** 7
- **Genres:** Fiction and Non Fiction

### Dataset Fields

| Column | Description |
| --- | --- |
| Name | Book title |
| Author | Author's name |
| User Rating | Average user rating |
| Reviews | Number of reviews |
| Price | Book price in USD |
| Year | Bestseller list year |
| Genre | Fiction or Non Fiction |

## 🛠️ Tools and Technologies

- **Python** — Data cleaning and analysis
- **Pandas** — Data manipulation
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical visualization
- **Jupyter Notebook** — Interactive analysis
- **Power BI** — Interactive dashboard
- **DAX** — KPI calculations

## 🔍 Analysis Questions

1. What is the average rating of the books?
2. What is the distribution of book reviews?
3. Which book has the highest price?
4. What is the correlation between rating and price?
5. What is the distribution of book genres?

## 📈 Key Findings

| Metric | Result |
| --- | --- |
| Total Book Records | 550 |
| Average Rating | 4.62 |
| Highest Price | $105 |
| Rating–Price Correlation | −0.133 |
| Non Fiction | 310 (56.36%) |
| Fiction | 240 (43.64%) |

### Insights

- Non Fiction accounts for the larger share of bestseller records.
- Most records have relatively fewer reviews, with a small number receiving exceptionally high review counts.
- Price and user rating have a weak negative linear correlation.
- The highest-priced title is **Diagnostic and Statistical Manual of Mental Disorders, 5th Edition: DSM-5**, listed at $105 in 2013 and 2014.

## 🧹 Data Cleaning

The following steps were performed.

- Imported the relevant Excel worksheet.
- Checked data types and missing values.
- Removed extra rows without book titles.
- Checked for duplicate records.
- Converted numerical columns to appropriate data types.
- Exported the cleaned dataset to CSV.

## 📊 Power BI Dashboard

The dashboard includes

- Total Book Records
- Highest Price
- Average Rating
- Average Reviews
- Genre Distribution
- User Rating vs Price
- Average Book Rating by Year and Genre
- Interactive Year and Genre Filters

### Dashboard Preview

![Amazon Bestsellers Dashboard](<img width="1417" height="803" alt="Screenshot 2026-12-19 144849" src="https://github.com/user-attachments/assets/6ffd32d3-5198-4fd6-8da6-34aeec37807e" />
)

## 📁 Project Structure

```text
Amazon-Bestsellers-Analysis/
├── README.md
├── Amazon_Best_Seller_Book_Analysis.ipynb
├── Amazon_Bestsellers_Cleaned.csv
├── Amazon_Bestsellers_Analysis.pbix
└── Dashboard.png
```

## ▶️ How to Run

### Python Analysis

1. Clone or download this repository.
2. Install the required libraries.

```bash
pip install pandas openpyxl matplotlib seaborn notebook
```

3. Open the `.ipynb` file in Jupyter Notebook or PyCharm.
4. Update the Excel file path to your local dataset.
5. Run the notebook cells in order.

### Power BI Dashboard

1. Open the `.pbix` file in Power BI Desktop.
2. Update the CSV source path if required.
3. Explore the dashboard using the slicers.

## 🎯 Project Outcome

This project demonstrates practical skills in

- Data cleaning
- Exploratory data analysis
- Statistical analysis
- Data visualization
- Power BI reporting
- DAX measures

## 📌 Notes

Each record represents a book's appearance in the yearly bestseller dataset. A title can appear in multiple years. The dataset does not include actual sales volumes.

## 🙏 Acknowledgements

This project uses the Amazon Bestselling Books dataset covering 2009–2019.

---

⭐ If you found this project useful, consider giving it a star.
