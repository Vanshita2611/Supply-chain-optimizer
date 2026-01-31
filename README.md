
# 🚀 AI-Powered Supply Chain: Demand Forecasting & Inventory Optimization

This project demonstrates how **Artificial Intelligence (AI)** can support **demand forecasting** and **inventory decisions** in a supply chain context.

The notebook is designed as an **educational, end-to-end example**, showing how raw sales data can be transformed into:
- Demand forecasts
- Inventory policies
- Actionable business recommendations

No advanced data science knowledge is required to understand the logic.

---

## 🧠 What Problem Does This Project Solve?

Supply chain teams often struggle with:
- Uncertain customer demand
- Overstocking or stockouts
- Manual, rule-based inventory decisions

This project answers:
- *How much will customers buy in the future?*
- *When should we reorder stock?*
- *How much should we order to minimize costs?*

---

## 📊 What Does the Notebook Do? (High-Level Flow)

1. **Generate realistic sales data**
2. **Analyze demand patterns**
3. **Forecast future demand using AI**
4. **Calculate optimal inventory levels**
5. **Simulate daily warehouse operations**
6. **Provide clear business recommendations**

---

## 🧪 Module 1: Synthetic Data Generation

Because real company data cannot be shared, the project creates **synthetic sales data** that mimics real-world behavior.

The generated data includes:
- Multiple products
- Daily sales
- Weekly seasonality (weekdays vs weekends)
- Long-term trends
- Random market noise

📌 **Why this matters:**  
This makes the notebook fully reproducible and safe to share publicly.

---

## 🔍 Module 2: Exploratory Data Analysis (EDA)

Before forecasting, the data is explored to understand:
- Sales trends over time
- Seasonal patterns
- Differences between products

Visualizations help answer questions like:
- Is demand growing or declining?
- Are there weekly or monthly patterns?
- Which products are more volatile?

📌 **Why this matters:**  
Good forecasts start with understanding the data.

---

## 🧩 Demand Decomposition

Sales data is split into three components:
- **Trend** – long-term direction
- **Seasonality** – repeating patterns
- **Residuals** – random fluctuations

📌 **Why this matters:**  
It helps explain *why* demand changes, not just *how much* it changes.

---

## 🔮 Module 3: AI Demand Forecasting (Prophet)

The forecasting model used is **Prophet**, developed by Meta (Facebook).

### Why Prophet?
- Works well with business time series
- Handles seasonality automatically
- Robust to outliers
- Easy to interpret (manager-friendly)

### What the model predicts:
- Daily demand for each product
- Forecast horizon: **60 days**
- Includes confidence intervals

📌 **Important:**  
This is not a “black box” deep learning model. Prophet is transparent and suitable for business use.

---

## 📦 Module 4: Inventory Optimization

Forecasts are translated into **inventory decisions** using classic supply chain formulas.

### Key concepts used:
- **EOQ (Economic Order Quantity)**  
  Optimal order size that minimizes:
  - Ordering costs
  - Holding costs

- **ROP (Reorder Point)**  
  Inventory level at which a new order should be placed, based on:
  - Lead time
  - Demand variability
  - Safety stock

📌 **Why this matters:**  
AI predictions are useless unless they lead to better operational decisions.

---

## 🎮 Module 5: Inventory Simulation

A daily inventory simulation is run for **60 days**, showing:
- Inventory levels
- Customer demand
- Reorder triggers
- Order arrivals
- Potential stockouts

The simulation acts like a **digital twin** of a warehouse.

📌 **Why this matters:**  
Managers can see *what will happen* before making real decisions.

---

## 📝 Actionable Recommendations

At the end of the notebook, the system automatically:
- Evaluates inventory health
- Flags risk of stockouts
- Confirms if current policies are safe
- Generates a readable summary report

Example output:
- ✅ Inventory healthy
- ⚠️ Reorder required
- ❌ High risk of stockout

---

## 🛠️ Technologies Used

- **Python**
- **Pandas & NumPy** – data processing
- **Prophet** – demand forecasting
- **Plotly** – interactive charts
- **Classical inventory formulas** (EOQ, ROP)

---

## 🎯 Who Is This Project For?

- Supply Chain Managers
- Demand Planners
- Operations Analysts
- Students learning supply chain analytics
- Anyone curious how AI supports business decisions

---

## 🚧 Limitations & Next Steps

Current version:
- Uses synthetic data
- Single forecasting model

Possible extensions:
- Multiple models comparison
- Service level optimization
- Cost-based KPI dashboard
- Streamlit “Control Tower” app

---

## 📌 Key Takeaway

This project shows that **AI in supply chain is not magic** — it is a structured process:
> Data → Insight → Forecast → Decision → Simulation → Action
