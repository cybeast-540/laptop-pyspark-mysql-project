# Laptop E-Commerce Sales Analysis
### MySQL | PySpark | Python | Google Colab

A data analysis project on a laptop e-commerce dataset using SQL for structured querying and PySpark for big data processing and transformation.

---

## Dataset
- 1000 records of laptop orders
- 20 columns including brand, category, processor, price, discount, city, payment method, order status and rating
- Brands covered: Dell, HP, Lenovo, Apple, Asus, Acer, MSI, Samsung
- Cities covered: Mumbai, Delhi, Bangalore, Chennai, Hyderabad, Pune, Kolkata, Ahmedabad

---

## Project Structure

```
├── laptop_colab.ipynb       # Main Jupyter Notebook (Google Colab ready)
├── laptop_sales.csv         # Dataset
└── README.md
```

---

## What's Inside the Notebook

**SQL Analysis**
- Total sales and revenue by brand
- Category wise orders and average price
- City wise revenue breakdown
- Order status distribution
- Top 5 highest value orders
- Average rating per brand
- Payment method usage
- Yearly sales trend
- High discount delivered orders

**PySpark Analysis**
- Load and inspect dataset
- Null check and deduplication
- Brand wise and category wise aggregations
- Filter delivered orders
- Add new columns - discount amount and price segment
- Year wise sales trend
- Rating analysis by category
- Save processed data as CSV

---

## How to Run

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `laptop_colab.ipynb`
3. Run the first cell and upload `laptop_sales.csv` when prompted
4. Click **Runtime → Run All**

No local setup or installation required.

---

## Key Findings

- Gaming and Workstation laptops generate the highest revenue
- Mumbai and Delhi are the top revenue generating cities
- UPI and Credit Card are the most used payment methods
- Most orders fall in the Mid Range price segment (40K - 1L)
- Discounts above 15% are mostly seen in Gaming and Workstation categories

---

## Tools Used

- Python
- SQLite (MySQL style queries)
- PySpark
- Pandas
- Google Colab
