# 📊 E-Commerce Sales & Profit Analysis Dashboard (Power BI)

## 📌 Project Overview
This project analyzes the **2018 sales and profit performance** of an Indian e-commerce retail store. Using Microsoft Power BI, an interactive dashboard was built to track revenue, profitability, customer ordering patterns, payment preferences, and regional performance across India.

## 📂 Dataset Description
The project uses two relational CSV datasets connected via a one-to-many relationship on **`Order ID`**:

1. **`Details.csv` (`Details_5narte.csv`)**
   * **Description:** Contains transaction-level financial and product details for every order.
   * **Columns:** `Order ID`, `Amount` (Sales), `Profit`, `Quantity`, `Category` (Electronics, Clothing, Furniture), `Sub-Category` (Phones, Saree, Chairs, Printers, etc.), and `PaymentMode` (COD, UPI, Credit Card, Debit Card, EMI).

2. **`Orders.csv` (`Orders_2DjP-N.csv`)**
   * **Description:** Contains order dates, customer names, and geographical details.
   * **Columns:** `Order ID`, `Order Date` (Jan 2018 – Dec 2018), `CustomerName`, `State`, and `City`.

## 🖼️ Dashboard Preview
![Power BI Dashboard](images/dashboard.png)
*(Note: Replace `images/dashboard.png` with the actual path to your screenshot file)*

## 📈 Key Analysis & Insights
* **Category & Sub-Category Performance:** Compares total revenue, profit margins, and units sold across Electronics, Clothing, and Furniture.
* **Geographical Distribution:** Identifies top-performing states (such as Maharashtra, Madhya Pradesh, Uttar Pradesh, and Delhi) and high-revenue cities.
* **Payment Mode Preferences:** Analyzes customer payment behavior across Cash on Delivery (COD), UPI, Credit/Debit Cards, and EMI.
* **Monthly Sales & Profit Trends:** Tracks seasonal spikes and monthly fluctuations throughout 2018.

## 🛠️ Tools & Skills Used
* **Microsoft Power BI:** Data Cleaning (Power Query), Data Modeling, DAX Measures, and Interactive Visuals.
* **CSV / Excel:** Data storage and initial exploration.
