# User Manual — Oceanic Predict

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Getting Started](#2-getting-started)
- [3. Uploading Your Data](#3-uploading-your-data)
- [4. Dashboard](#4-dashboard)
- [5. Demand Forecast (Predicciones)](#5-demand-forecast-predicciones)
- [6. Historical Sales (Ventas Históricas)](#6-historical-sales-ventas-históricas)
- [7. Inventory (Inventario)](#7-inventory-inventario)
- [8. Audit Logs](#8-audit-logs)
- [9. Frequently Asked Questions](#9-frequently-asked-questions)
- [10. Glossary](#10-glossary)

---

## 1. Introduction

Oceanic Predict is a demand forecasting and inventory management platform designed for small and medium-sized businesses (SMEs). It helps business owners, operations managers, and data analysts make better stock and purchasing decisions by turning historical sales and inventory data into 90-day demand predictions.

The platform works in three steps: you upload your data, the system trains a statistical forecasting model per product — each identified by a unique code called a **SKU** (Stock Keeping Unit) — and results appear automatically across the dashboard, forecast views, and inventory module. No configuration or data science expertise is required.

This manual covers every section of the platform. Whether you are logging in for the first time or looking for a specific feature, each section below describes what you will see and how to use it.

---

## 2. Getting Started

### 2.1 Logging In

Open a web browser and navigate to the platform URL. You will land on the login page.

![Login page](https://github.com/user-attachments/assets/42e279b3-b594-4fea-8db1-321bc2971199)

Enter your email address and password, then click **Ingresar al Dashboard**. If your credentials are correct, you will be redirected to the Dashboard automatically.

If the login fails, check that you are using the correct email and that Caps Lock is off. Contact your system administrator if you cannot access your account.

### 2.2 Navigating the Platform

Once logged in, a sidebar menu appears on the left side of every page. It contains the following sections:

| Menu Item | Description |
|-----------|-------------|
| **Dashboard** | Summary view with KPIs, alerts, and key charts |
| **Predicciones** | 90-day demand forecasts per product |
| **Ventas Históricas** | Explore and filter historical sales transactions |
| **Inventario** | Stock levels, reorder alerts, and stock projections |
| **Ingesta de Datos** | Upload your sales and inventory files |
| **Audit Logs** | History of data uploads and model executions |

![Sidebar navigation](https://github.com/user-attachments/assets/eeae5a68-3adb-4a9f-b882-a02010c94349)

Click any item to navigate to that section. The sidebar can be collapsed to a narrow icon-only view by clicking the arrow at the top — useful on smaller screens or when you want more space for charts.

Your name and role appear at the bottom of the sidebar. Click **Cerrar sesión** to log out at any time.

---

## 3. Uploading Your Data

> **Start here if you are using the platform for the first time.** The dashboard and forecasts require sales data to display anything meaningful.

Navigate to **Ingesta de Datos** in the sidebar.

![Data ingestion page](https://github.com/user-attachments/assets/e222fb0e-455e-4dca-9915-808b0ea52615)

### 3.1 Uploading Sales Data

Sales data is required for the platform to generate demand forecasts.

1. In the **Cargar Archivos** card, make sure **Ventas** is selected (it is selected by default).
2. Drag your file into the upload area, or click the area to open a file picker.
3. The platform accepts **CSV, XLSX, and XLS** files up to 10 MB.
4. Once the file is selected, it appears in the list and begins uploading. You will see a progress bar followed by a **"Procesando datos..."** message while the server validates and stores the records. This is normal — wait for it to complete before navigating away.
5. A green **"Procesado exitosamente"** badge with the row count confirms the upload succeeded. If an error occurred, a red message will appear explaining the reason.
6. To verify your file looks correct, click the **eye icon** next to a successfully processed file to preview the first 10 rows.

![Upload success](https://github.com/user-attachments/assets/d78ec16a-bedc-4014-8422-0324312c24b5)

**Required columns for sales files:**

| Column | Description |
|--------|-------------|
| `date` | Transaction date (YYYY-MM-DD format) |
| `item_id` | Product identifier (SKU) |
| `units_sold` | Number of units sold on that date |
| `sell_price` | Unit price at the time of sale |

Optional columns such as `store_id`, `cat_id`, and `dept_id` are accepted and will be used for filters on the sales and dashboard pages.

> **After uploading sales data, the platform automatically starts training the forecast model in the background.** This process can take several minutes. You can monitor progress from the **Predicciones** page, which will show a processing notice until training is complete.

### 3.2 Uploading Inventory Data

Inventory data allows the platform to calculate reorder points, flag slow-moving stock, and project when stock levels will fall below safe thresholds.

1. In the **Cargar Archivos** card, click the **Inventario** button to switch the upload type.
2. Drag and drop your inventory file or click to browse.
3. The same format rules apply (CSV, XLSX, XLS, up to 10 MB).

**Required columns for inventory files:**

| Column | Description |
|--------|-------------|
| `date` | Inventory snapshot date |
| `item_id` | Product identifier (SKU) |
| `store_id` | Store or location identifier |
| `inventory_on_hand` | Total units physically in stock |
| `lead_time_days` | Supplier lead time — the number of days from when you place an order to when goods arrive |
| `unit_cost` | Cost per unit (used to calculate the value of capital tied up in slow-moving stock) |

### 3.3 Re-uploading Data

You can upload updated files at any time. The platform uses a smart update strategy: new records are added and existing records for the same product and date are refreshed — **no duplicates are created**, and historical data already in the system is preserved.

### 3.4 Viewing Upload History

Click the **Historial de Cargas** tab to see a full list of previously uploaded files, including their status, number of records processed, and any error messages.

![Upload history tab](https://github.com/user-attachments/assets/6ca29af8-f14c-471f-a9ea-803645a07a3e)

### 3.5 Error Messages

If a file is rejected, the platform displays a red error message below the file name explaining the reason. The most common causes are:

- **Unsupported format:** Only `.csv`, `.xlsx`, and `.xls` are accepted. Files like `.pdf` or `.docx` are rejected immediately.
- **Missing required columns:** The error message lists which columns are absent. Add the missing columns to your file and re-upload.
- **Empty or corrupted file:** Ensure the file contains at least one data row with valid values in all required fields.

---

## 4. Dashboard

The Dashboard is the first page you see after logging in. It provides a real-time snapshot of your business: sales performance, demand alerts, and inventory health — all in one view.

![Dashboard overview 1](https://github.com/user-attachments/assets/ab31b39a-acfd-469f-b5e7-0abf12d7bf44)

![Dashboard overview 2](https://github.com/user-attachments/assets/c0c44426-75d2-4468-b248-7338a138584a)

### 4.1 KPI Cards

Four metric cards appear at the top of the dashboard:

| Card | What it shows |
|------|---------------|
| **Ventas del Mes** | Total revenue for the current month, with percentage change vs. the previous month |
| **Unidades en Stock** | Total units currently in inventory across all SKUs |
| **SKUs Pronosticados** | Number of products for which a demand forecast is available |
| **Alertas Activas** | Total number of active stockout alerts, highlighting how many are critical |

The percentage change indicator on **Ventas del Mes** uses green for improvement and red for decline. If no data has been uploaded yet, each card displays a prompt indicating which file is needed.

> **What to do:** A declining **Ventas del Mes** is a signal to investigate further — check the **Predicciones** page to see if the drop is expected or if a demand alert explains it. A rising **Alertas Activas** means products need restocking attention; go to the alert tables below or the **Inventario** page to act.

### 4.2 Summary Charts

Below the KPI cards, two charts provide an immediate visual overview of demand and inventory health:

| Chart | What it shows |
|-------|--------------|
| **Top 5 SKUs — Demanda Pronosticada** | The five products with the highest forecast demand over the next 90 days — useful for prioritizing purchasing budgets |
| **Top SKUs por Stock** | Current stock levels compared to the reorder point for each product, making it easy to spot which SKUs are running closest to their threshold |

### 4.3 Stockout Alerts Table

Below the charts, the left alert panel lists all products currently at risk of running out of stock before the next supplier delivery arrives:

| Column | Meaning |
|--------|---------|
| **Estado** | Alert severity — **Critical** means stock will run out within the lead time window; **Low** means stock is running low but not immediately at risk |
| **SKU** | Product identifier |
| **Días hasta sin stock** | How many days of stock remain at the current demand rate |
| **Stock / Demanda** | Current stock level compared to average daily demand |
| **Pedir** | Suggested quantity to order, including a 25% safety margin on top of forecasted demand during the lead time |

Alerts are sorted from most urgent to least, so the first row always represents the product requiring immediate action.

> **Forecast vs. historical data:** A banner at the top of the alert table indicates whether reorder quantities are based on the demand forecast (more accurate) or on historical sales averages (used as a fallback when no forecast is available yet). If you see a warning banner, upload sales data and wait for the model to finish training to get forecast-based recommendations.

### 4.4 Demand Alerts Table

The right alert panel surfaces products whose **predicted demand** deviates significantly from their recent historical behavior. A demand alert does not mean stock is currently low — it means that sales volume is expected to change substantially.

Each row shows:

| Column | Meaning |
|--------|---------|
| **Tipo** | Alert type: combines severity (Crítico ≥ 40% deviation / Atención ≥ 25%) and direction (Surge = demand rising / Decline = demand falling) |
| **SKU** | Product identifier |
| **Desviación** | Percentage by which predicted demand differs from the recent historical average |
| **Histórico → Pronóstico** | Historical daily average vs. forecast daily average, so you can see the actual expected change in units |

A question mark icon next to the table header opens a help tooltip explaining how to interpret the figures.

![Demand alerts table](https://github.com/user-attachments/assets/e7cec1e4-3be9-43c0-a2b6-bba6b8a58b08)

> **How to act on alerts:** For a surge alert, go to **Inventario** to confirm you have enough stock to meet higher demand. For a decline alert, consider placing a smaller order next time to avoid overstocking.

### 4.5 Category Distribution

Below both alert tables, a **Distribución por Categoría** chart shows a breakdown of sales by product category (FOODS, HOUSEHOLD, HOBBIES), giving a quick sense of where revenue is concentrated.

---

## 5. Demand Forecast (Predicciones)

Navigate to **Predicciones** in the sidebar. This page shows the statistical forecast for each product for the next 90 days, generated automatically after each sales data upload.

![Predictions page overview 1](https://github.com/user-attachments/assets/0ee3ead6-88be-4e62-870b-23a80fe93131)

![Predictions page overview 2](https://github.com/user-attachments/assets/6f73809c-2e46-45b4-bc13-35bd7ddea78d)

### 5.1 Summary Cards

Three cards at the top summarize the forecast:

- **Forecast 90 días:** Aggregate expected demand across all products for the full forecast window
- **Pico de Demanda:** The single highest predicted demand value and its date
- **SKUs Modelados:** Number of products for which a forecast was generated

### 5.2 Forecast Chart

The main chart displays:

- **Historical sales** (solid line) — actual units sold over the last 60 days (or last 26 weeks in weekly view)
- **Predicted demand** (shaded area) — the 90-day forecast from the last training run
- **Confidence bands** — upper and lower bounds within which demand is expected to fall; a wider band means more uncertainty in the forecast

A vertical dashed line marks the boundary between actual history and forecast.

**Switching views:**

- Click **Agregado** to see the combined forecast across all products — useful for total purchasing budget planning.
- Click **Por SKU** and select a product from the dropdown to view the forecast for a single item.
- Use the **Diario / Semanal** toggle to switch between day-by-day and week-by-week granularity.

![Predictions chart SKU view](https://github.com/user-attachments/assets/1224952f-c9af-452a-999b-66f2b57b04dc)

> **What to do with this chart:** Use the 90-day aggregate view to plan your total purchasing budget. Switch to **Por SKU** before placing a supplier order to confirm how many units of each product you are expected to need. Wide confidence bands on a specific product mean higher uncertainty — order conservatively for those SKUs and monitor actual sales closely.

### 5.3 SKU Summary Table

Below the chart, a table lists every modeled product. Click any row to load that product's individual forecast in the chart above — the view switches to **Por SKU** automatically.

| Column | Description |
|--------|-------------|
| **SKU** | Product identifier |
| **Total 90d** | Total forecast demand for the next 90 days |
| **Próx. 30d** | Next 30 days — for near-term reorder decisions |
| **Próx. 60d** | Next 60 days |
| **Pico** | Highest expected demand value and its date |
| **Tendencia** | Whether demand is trending up, down, or flat, with percentage change |

> **Reading the Tendencia column:** A rising trend means demand is growing — plan larger orders and verify inventory levels. A falling trend means demand is softening — order more conservatively to avoid excess stock.

### 5.4 Model Accuracy Metrics

Click **Ver métricas del modelo** to open the accuracy panel. Review this before making major purchasing decisions based on the forecasts.

![Model metrics dialog](https://github.com/user-attachments/assets/dea16132-1723-4ff3-bb85-248f8afe384e)

The panel shows:

- **Reliability banner** — classifies overall model quality as **Alta fiabilidad** (80%+ of SKUs with MAPE below 30%), **Fiabilidad moderada** (60–80%), or **Fiabilidad baja** (below 60%). A green banner means forecasts are reliable enough for most purchasing decisions; an orange or red banner means you should treat projections with extra caution.
- **Aggregate metrics** — five accuracy indicators for the entire model. Each card is color-coded by quality tier and has a **hover tooltip** with a plain-language explanation of what the metric means — hover over any card if you want to understand it better.
- **Per-SKU table** — individual accuracy sorted from best to worst. SKUs marked as "Alta incertidumbre" have less reliable forecasts; plan smaller, more frequent orders for those products.

> **Key metric to watch: MAPE** (Mean Absolute Percentage Error) — think of it as the average percentage gap between what the model predicted and what actually sold. Below 15% is excellent; below 30% is acceptable for most purchasing decisions. If a product's MAPE is above 30%, validate its forecast manually against the **Ventas Históricas** page before ordering.

### 5.5 Exporting Forecasts

Click **Exportar Predicciones** to download the full forecast dataset as a CSV file. The file contains all SKUs and all forecast dates and can be opened directly in Excel.

---

## 6. Historical Sales (Ventas Históricas)

Navigate to **Ventas Históricas** in the sidebar. This page lets you explore all historical sales transactions, filtered by product, store, category, and time period.

> **When to use this page:** Check here to validate a forecast that seems off, to identify seasonal patterns before placing an order, or to review performance for a specific product or store over a past period.

![Historical sales page overview](https://github.com/user-attachments/assets/a0d7ac1b-4de8-4333-9594-311bec1dfaa6)

### 6.1 Selecting a Time Period

Use the period buttons at the top to set the analysis window:

| Button | Data shown |
|--------|-----------|
| **1 mes** | Last 30 days, compared to the previous 30 days |
| **3 meses** | Last 90 days, compared to the previous 90 days |
| **6 meses** | Last 180 days, compared to the previous 180 days |
| **Todo** | All available data |

The three KPI cards (Unidades Vendidas, Ingresos Totales, SKU Más Vendido) update automatically and show the percentage change vs. the previous equivalent period.

### 6.2 Filtering Sales Data

Four filters let you narrow down the data:

- **Search by SKU:** Type part of a product code to filter the chart and table to matching products.
- **Store filter:** Dropdown to view a single store or location.
- **Category filter:** Dropdown to select FOODS, HOUSEHOLD, or HOBBIES.
- **Clear filters:** Removes all active filters. Active filters also appear as removable chips below the filter row — click the **X** on any chip to remove that filter individually.

![Sales filters with active chips](https://github.com/user-attachments/assets/8f357523-c0df-42e9-9512-0a319f6a712f)

### 6.3 Units Sold Chart

A horizontal bar chart shows the top-selling products ranked by units sold in the selected period. Use the **Top 8 / Top 20 / Todos** buttons to control how many products appear.

### 6.4 Transactions Table

The table shows individual sales records with date, SKU, store, category (color-coded badge), units sold, unit price, and total revenue.

- **Sorting:** Click any column header to sort. Click again to reverse the order.
- **Pagination:** Use the numbered page buttons and Previous/Next arrows at the bottom. The current range and total record count are shown on the left.

![Transactions table](https://github.com/user-attachments/assets/d6baf146-8983-479a-888d-4fb0b423dc3f)

### 6.5 Exporting Sales Data

Click **Exportar CSV** at the top right to export all filtered and sorted records. Active filters are applied to the export — what you see on screen is exactly what you get in the file.

---

## 7. Inventory (Inventario)

Navigate to **Inventario** in the sidebar. This page shows the current stock status for every product and helps you plan replenishment based on demand forecasts.

![Inventory page overview](https://github.com/user-attachments/assets/fa23847a-ed05-4d35-b8a8-a6368e95918a)

### 7.1 Summary Cards

Four cards summarize the current inventory situation:

| Card | What it means |
|------|--------------|
| **Total en Stock** | Total units across all products and locations |
| **Por Reordenar** | Products whose current stock is at or below the reorder point — these need immediate attention |
| **Movimiento Lento** | Products with more than 90 days of stock on hand at their current sales rate — cash tied up rather than turning over |
| **Capital Inmovilizado** | Total monetary value sitting in slow-moving or dead stock — money that could be freed through promotions or order reductions |

A red value on **Por Reordenar** or an orange value on **Movimiento Lento** signals that action is needed.

### 7.2 Table View

Click **Vista Tabla** to see a detailed row for every SKU. Each row includes two stock fields worth distinguishing:

- **Stock** — total units physically present in the warehouse
- **Disponible** — units available to fulfill orders (may be lower if some units are reserved or on hold)

The table also shows lead time, unit cost, next-month forecast, reorder point, days of stock remaining, and immobilized capital value.

Status badges communicate priority at a glance:

| Badge | Color | Meaning |
|-------|-------|---------|
| **Reordenar** | Red | Stock is at or below the reorder point — place an order now |
| **Atención** | Orange | Stock will cover the lead time period but falls short of the recommended 25% safety buffer — consider placing an order soon |
| **Mov. Lento** | Yellow | More than 90 days of stock at the current sales rate |
| **Stock Muerto** | Red | More than 180 days of stock — consider promotions or writedowns |
| **OK** | Green | Stock levels are healthy |

### 7.3 Projection View

Click **Vista Proyección** to switch to the stock forecast grid. This view shows one card per product projecting how stock levels will evolve over the next 30 days based on the demand forecast. Cards with active alerts appear first so the most urgent products are always visible at the top.

![Inventory projection grid 1](https://github.com/user-attachments/assets/3864830b-a164-4990-920d-e3a194bbc953)

![Inventory projection grid 2](https://github.com/user-attachments/assets/4e78f3b4-71a5-4895-832d-f87c61d1ffb9)

Each card shows the SKU, store, status badge, and a miniature line chart of the projected stock level declining over 30 days. A dashed orange line marks the reorder point. Use the **SKU dropdown** at the top of the grid to filter down to a single product and see a larger view.

Click any card to open a detail dialog:

![Inventory projection detail](https://github.com/user-attachments/assets/542df3ee-c21b-49df-aab6-ea0b2c0c87fa)

The detailed chart pinpoints the exact day the stock is projected to cross the reorder point, along with a text summary — for example: *"Cruza el punto de reorden el día 12"* or *"Stock suficiente para los próximos 30 días."* That day is when you should place your order, so it arrives before stock runs out given your supplier's lead time.

### 7.4 Exporting Inventory Data

Click **Exportar Inventario** to export the full inventory dataset, including all calculated fields (reorder point, days of stock, immobilized capital).

---

## 8. Audit Logs

Navigate to **Audit Logs** in the sidebar. This page provides a complete record of all data uploads and model training runs. Check here when you want to confirm a file was processed correctly, find out why a forecast did not update, or monitor system activity over time.

![Audit logs page overview](https://github.com/user-attachments/assets/37cc134f-6c40-4db7-a445-cb7bbfee21e5)

### 8.1 Summary Cards

Four cards at the top show aggregate counts: total data uploads and how many succeeded; total model training runs and how many succeeded.

### 8.2 Data Upload Logs

The **Cargas de datos** tab lists every file uploaded to the platform:

| Column | Description |
|--------|-------------|
| **#** | Sequential upload number |
| **Archivo** | File name |
| **Tipo** | Ventas (blue badge) or Inventario (purple badge) |
| **Fecha** | Upload date and time |
| **Estado** | Éxito (success) or Error |
| **Registros** | Number of rows processed |
| **Error** | Error message if the upload failed (shown in red) |

### 8.3 Model Execution Logs

The **Ejecuciones del modelo** tab lists every time the forecast model was retrained:

| Column | Description |
|--------|-------------|
| **#** | Sequential run number |
| **Fecha** | When the training run started |
| **SKUs** | Number of products trained |
| **Estado** | Success or Error |
| **MAE prom.** | Average Mean Absolute Error across all modeled SKUs for that run |
| **RMSE prom.** | Average Root Mean Square Error across all modeled SKUs |
| **MAPE prom.** | Average Mean Absolute Percentage Error across all modeled SKUs |
| **Coverage prom.** | Average prediction interval coverage across all modeled SKUs |
| **Duración (s)** | Training time in seconds |
| **Error** | Error message if the training run failed |

Reviewing these logs over time lets you track whether forecast accuracy is improving as more data is uploaded.

---

## 9. Frequently Asked Questions

### What is the difference between Stockout Alerts and Demand Alerts?

They signal different problems. **Stockout alerts** (left panel on the Dashboard) warn you that a product's physical stock is running low and may run out before your next delivery arrives — the action is to place an order now. **Demand alerts** (right panel) warn you that predicted sales volume for a product will be significantly higher or lower than usual — the action is to adjust your next order quantity accordingly. Both types are important, but they require different responses.

### How long does the model take to train after I upload data?

Training can take several minutes depending on the size of your dataset. The **Predicciones** page shows a processing notice while the model is running — once it finishes, forecasts and inventory analysis update automatically.

### Can I upload data more than once?

Yes. Re-uploading does not create duplicates. Existing records for the same product and date are refreshed, and new records are added. Upload updated data as often as you need.

### The Predictions page shows no data. What should I do?

First confirm that you have uploaded at least one sales file on the **Ingesta de Datos** page. If data was uploaded and nothing appears, check the **Audit Logs** for errors on the last upload or the last model execution — the error message there will tell you what went wrong.

### A forecast looks very different from what I expected. How do I validate it?

Go to **Ventas Históricas** and review the sales history for that product. Forecasts are based on past patterns, so if something unusual happened — a promotion, a supply disruption, a one-off bulk order — the model may have learned from that anomaly. If the historical data looks abnormal for a specific period, consider re-uploading a corrected file. You can also check the product's MAPE by clicking **Ver métricas del modelo** on the Predicciones page: a high MAPE means the model has lower confidence in that product's forecast.

### Which page should I check first each day?

Start with the **Dashboard** — it gives you an immediate view of active alerts, this month's revenue trend, and stock health. If you see alerts, go to **Inventario** to act on them. Before placing supplier orders, visit **Predicciones** for the 90-day forecast. Use **Ventas Históricas** when you need to investigate a specific product's past performance or validate a forecast.

### What file formats are supported?

CSV (`.csv`), Excel 2007+ (`.xlsx`), and older Excel format (`.xls`). Files must not exceed 10 MB. Formats such as `.pdf`, `.docx`, and `.txt` are rejected with a clear error message.

### The inventory page shows "Capital Inmovilizado" highlighted. What should I do?

It means some products have more stock on hand than they can sell in the near term — cash that is sitting idle rather than generating revenue. Review the slow-moving items in the inventory table and consider running a promotion to move the stock, reducing the size of future orders for those products, or negotiating a return with your supplier if possible.

---

## 10. Glossary

| Term | Definition |
|------|-----------|
| **Bias** | The average over- or under-prediction across the forecast period. A positive bias means the model tends to overestimate demand; a negative bias means it tends to underestimate. Visible in the model metrics panel. |
| **Capital Inmovilizado** | The total monetary value of inventory that has not sold within a reasonable period. A high value indicates cash tied up in stock rather than generating revenue. |
| **Cobertura del Intervalo** *(Coverage prom.)* | The percentage of actual sales observations that fell within the model's predicted confidence bands. A well-calibrated model typically achieves 80–90% coverage. |
| **Días de Stock** | How many days the current inventory level will last at the present sales rate. Calculated as current stock ÷ average daily demand. |
| **Lead Time** | The number of days between placing a replenishment order with a supplier and receiving the goods. Provided when uploading inventory data; used to calculate the reorder point. |
| **MAE** *(Mean Absolute Error)* | The average absolute difference, in units, between what the model predicted and what actually sold. Expressed in the same units as sales — lower is better. |
| **MAPE** *(Mean Absolute Percentage Error)* | The average percentage gap between predicted and actual sales. Below 15% is excellent; below 30% is acceptable for most purchasing decisions. |
| **Movimiento Lento** *(Slow-moving stock)* | A product with more than 90 days of supply on hand at the current sales rate. Flagged in the inventory table and KPI cards; indicates capital tied up in stock that is not turning over at an acceptable pace. |
| **Punto de Reorden** *(Reorder Point)* | The stock level at which a replenishment order must be placed to avoid running out before the next delivery arrives. Calculated from average daily demand, lead time, and safety stock. |
| **RMSE** *(Root Mean Square Error)* | A forecast accuracy metric that penalizes large prediction errors more heavily than MAE. Expressed in the same units as sales. |
| **Safety Stock** *(Stock de Seguridad)* | A buffer quantity held above the reorder point to absorb unexpected demand spikes or supplier delays. The platform applies a 25% safety margin when calculating suggested order quantities. |
| **SKU** *(Stock Keeping Unit)* | The unique code that identifies each product. Throughout the platform, "SKU" and "product" are used interchangeably. |
| **Stock Muerto** *(Dead Stock)* | Inventory with more than 180 days of supply on hand at the current sales rate. Indicates stock that is not turning over and may require promotions or writedowns to clear. |
| **Stockout** | The state where a product's inventory reaches zero before the next supplier delivery arrives, resulting in lost sales. The platform's stockout alerts aim to prevent this. |
| **Tendencia** | Whether demand for a product is growing, declining, or flat over the forecast period. Shown in the SKU summary table on the Predicciones page. |
