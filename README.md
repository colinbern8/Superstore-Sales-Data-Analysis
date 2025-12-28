# Superstore Sales Data Analysis

A comprehensive data analysis project that explores superstore sales data to uncover key business insights and trends.

## 📊 Project Overview

This project analyzes superstore sales data to answer critical business questions including:
- Total sales amount across the entire dataset
- Top-performing products by sales
- Product categories with highest profitability
- Average sales value per order
- Monthly sales trends and peak performance periods

## 📁 Repository Structure

```
superstore-sales-data-analysis/
├── superstore_analysis.ipynb       # Main Jupyter notebook with all analyses
├── superstore_sales_data.csv       # Dataset containing sales records
└── README.md                        # This file
```

## 📈 Dataset

The `superstore_sales_data.csv` file contains sales transaction data with the following columns:
- **Product Name**: Name of the product sold
- **Category**: Product category
- **Sales**: Sales amount for the transaction
- **Order Date**: Date when the order was placed
- And other relevant transactional attributes

## 🔍 Key Analyses

The notebook includes the following analyses:

1. **Dataset Overview**: Row and column counts, missing value checks
2. **Total Sales**: Aggregate sales across all transactions
3. **Top 5 Products**: Best-selling products by revenue
4. **Category Performance**: Highest profit-generating categories
5. **Average Order Value**: Mean sales value per transaction
6. **Monthly Trends**: Identification of peak sales months

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook or JupyterLab
- pandas
- plotly (for visualizations)

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/superstore-sales-data-analysis.git
cd superstore-sales-data-analysis
```

2. Install required packages:
```bash
pip install pandas plotly jupyter
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `superstore_analysis.ipynb` and run all cells to see the analyses

## 📊 Usage

- Run cells sequentially to load data and perform analyses
- Modify filters or time periods to customize analysis results
- Extend with additional visualizations or metrics as needed

## 💡 Insights & Findings

Key findings from the analysis include:
- Identification of top-selling products and categories
- Monthly sales patterns to inform business decisions
- Average order values to assess transaction health

## 📝 Notes

- Ensure `superstore_sales_data.csv` is in the same directory as the notebook
- Date parsing is set to day-first format (dayfirst=True) - adjust if needed
- All currency values are formatted with two decimal places for clarity

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit pull requests for improvements.

## 📄 License

This project is open source and available under the MIT License.

## ✉️ Contact

For questions or suggestions, please open an issue in this repository.

---

**Last Updated**: December 2025
