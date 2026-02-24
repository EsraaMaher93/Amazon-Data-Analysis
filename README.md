
# Amazon Products & Reviews Analysis 🛒

## 📝 Description
This project aims to analyze Amazon product data and customer reviews. It covers the entire data pipeline from cleaning to storage and visualization.

### Steps Performed:
1. **Data Acquisition**: Sourced the dataset from Google Datasets.
2. **Data Cleaning**: Performed extensive cleaning using Python (handling missing values, duplicates, and data type conversion).
3. **Database Setup**: Created a MySQL database with structured tables for `products` and `reviews`.
4. **Data Migration**: Exported cleaned data from Python DataFrames to MySQL tables.
5. **Database Integration**: Linked Python with MySQL for advanced querying.
6. **Data Visualization**: Conducted visual analysis to explore relationships between prices, ratings, and categories.

---

## 🔧 Tools & Libraries
- **Language**: Python
- **Libraries**: Pandas, Matplotlib, Seaborn, WordCloud, SQLAlchemy
- **Database**: MySQL
- **Environment**: Jupyter Notebook / VS Code

---

## 📊 Key Findings
- Analyzed the correlation between **actual price** and **discounted price**.
- Visualized **discount percentages** across different categories using Boxplots.
- Generated a **WordCloud** to identify common themes in customer reviews.
- Merged product and review data to study the impact of price on ratings.
