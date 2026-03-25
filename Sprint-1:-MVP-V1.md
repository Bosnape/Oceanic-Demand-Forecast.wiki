# 1. Business Case

## 1.1 Business Description

Oceanic Demand Forecast is an advanced analytics platform designed for small and medium-sized enterprises (SMEs) in Colombia. The solution transforms historical operational data stored in ERPs into predictive strategic assets, enabling business owners to anticipate demand, optimize inventory, and improve cash flow.

The product is built within the Oceanic ecosystem — an ERP already used by Colombian SMEs — ensuring native integration with existing client data and reducing friction in adoption.

**The Problem**

Colombian SMEs generate large volumes of transactional data in their ERP systems but lack the tools and technical talent to extract predictive value from that information. This technology gap manifests in three recurring business problems:

Loss of sales due to stockouts (unforeseen supply shortages).
Capital tied up in slow-moving inventory.
Unanticipated cash flow problems that limit operations.

The target market is SMEs in the retail and distribution sector in Colombia that already use an ERP and are looking to move toward business intelligence without needing to hire their own Data Science teams.

**Value Proposition**

| Without Oceanic Demand Forecast | With Oceanic Demand Forecast |
| -- | -- |
Inventory decisions based on experience and intuition | 90-day demand forecasts per SKU based on real historical data
Frequent stockouts causing lost sales | Proactive critical stock alerts with optimized reorder points
Capital tied up in slow-moving products | Identification of slow-moving inventory to free up working capital
Unpredictable cash flow due to lack of visibility into future demand | Financial visibility to plan purchases and anticipate liquidity needs



## 1.2 Mission and Vision

**Mission**

To empower Colombian SMEs with accessible predictive intelligence tools integrated into their existing systems, transforming their operational data into more profitable and sustainable business decisions.

**Vision**

To be the reference predictive analytics ecosystem for SMEs in Latin America, where every company, regardless of size, can anticipate market demand, optimize its supply chain, and make financial decisions with the same precision as large corporations.


**Coherence between mission, vision and the proposed solution**

|Strategic Pillar | Statement (Mission/Vision) | How the MVP delivers it|
|-- | -- | -- |
Technology accessibility | Accessible tools with no technical requirements | Intuitive web dashboard; CSV/Excel upload with no ML knowledge needed
Integration with existing ecosystems | Integrated into existing systems (ERP) | Native Oceanic ERP API integration via POST /upload-sales and POST /upload-inventory
Predictive intelligence | Anticipate market demand with precision | Prophet pipeline with hyperparameter tuning and a 90-day forecast horizon per SKU
Profitability and sustainability | More profitable and sustainable business decisions | Reduces stockouts, frees up tied capital, and improves financial planning
Regional scale (LATAM) | Reference platform for Latin American SMEs | Cloud architecture (AWS/Azure) with microservices and Docker, designed to scale

## 1.3 Market Analysis

### Market Research

Colombia's business landscape is dominated by SMEs. The vast majority of registered companies in the country are micro, small, or medium-sized enterprises, and they represent the backbone of the national economy in terms of employment and GDP contribution. Most of these businesses already operate with some form of ERP or digital system, meaning the data exists — but the tools to extract predictive value from it do not.
At the regional level, the opportunity scales significantly. Latin America is home to tens of millions of SMEs, and the adoption of cloud-based SaaS tools is accelerating across the region, driven by businesses moving away from manual processes and spreadsheets for the first time.

### Market Segmentation

The market breaks down into three segments based on digital maturity:

- **ERP-connected SMEs** — businesses already using an ERP like Oceanic with structured transactional data but no predictive layer on top. This is the immediate target with zero onboarding friction.
- **CSV-ready SMEs** — businesses managing operations in spreadsheets or basic systems that can export and upload their data directly into the platform.
- **Broader LATAM SMEs** — the long-term growth segment, where cloud adoption is accelerating and the infrastructure gap is closing fast.

The most relevant industries within Colombia are retail, wholesale trade, food and beverages, and manufacturing — the sectors most exposed to the inventory and demand planning problems the platform solves.

### Target Customers

The ideal customer is a Colombian SME owner or operations manager in the retail or distribution sector, working with an ERP but making inventory and purchasing decisions reactively — after a stockout happens, not before. They typically manage dozens to hundreds of SKUs and feel the financial pressure of capital locked in unsold inventory or revenue lost to empty shelves.
Key behaviors and needs:

- They trust their ERP data but don't know how to act on it predictively.
- They lack the budget or expertise to hire a data analyst.
- They need a tool that takes their existing data and tells them, in plain terms, what to order and when.
- They are not looking for a complex BI platform — they need simplicity and immediate actionable output.

## 1.4 Product / Service

### Product / Service Description

Oceanic Demand Forecast is a web platform that connects to the data SMEs already have — through the Oceanic ERP API or a simple CSV upload — and produces 90-day demand forecasts per SKU using Meta's Prophet algorithm. Once the sales data is uploaded, an automated background pipeline trains a predictive model per product, stores the results, and surfaces them through an interactive dashboard.
The platform has three core components:

- **Data Ingestion** — dual module accepting CSV/Excel file uploads and direct API integration with the Oceanic ERP, covering both sales history and current inventory snapshots.
- **Predictive Engine** — built on Prophet with multiplicative seasonality, price as an external regressor, and holiday effects. Forecasts are generated at a 90-day horizon per SKU with upper and lower confidence bounds.
- **Decision Dashboard** — overlays historical sales with forward-looking projections, displays current stock levels per SKU, and is designed to surface critical stock alerts in the next development sprint.

### Value Proposition

The core promise is simple: stop making inventory decisions based on instinct and start making them based on what the data says is actually going to happen.


|Pain Point | What the platform delivers|
| -- | -- |
Stockouts causing lost sales | 90-day demand forecasts per SKU with proactive reorder alerts
Capital tied up in slow-moving inventory | Identification of low-rotation products to free up working capital
Reactive purchasing decisions | Forward-looking visibility to plan purchases before the problem arrives
No access to data science tools | Enterprise-grade ML engine with no technical expertise required

What makes the value proposition distinct is the combination of three things rarely found together in a single tool for SMEs: native ERP integration that eliminates manual data work, a production-grade ML engine that delivers real forecast accuracy, and a simplicity level designed for a business owner — not a data scientist.

# 2. Manual Functional Testing

## 2.1 Test Case Execution

All test cases are linked to their corresponding user stories in the project backlog.

---

### US-01 — File Upload

**TC-01 — Upload valid CSV file**

*Given a valid .csv file with the required columns, when the user uploads it, then the system parses it and displays a confirmation with the correct row and column count.*

Steps:
1. Navigate to the file upload page
2. Select a valid .csv file with the required columns (ex. SKU, date, quantity, sales)
3. Click the upload button

Expected result: File accepted, confirmation shown with correct row and column count.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/7fed72fe-03be-4288-a2cb-22405f3e67f8" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/329100c4-df7f-45c3-8050-652e5a0ac09c" width="1000"/> |
| 3 | <img alt="SS3" src="https://github.com/user-attachments/assets/b531e0a2-9017-421c-8171-5cdab92c419d" width="1000"/> |

Verdict: Pass

---

**TC-02 — Upload valid Excel file**

*Given a valid .xlsx file with the required columns, when the user uploads it, then the system parses it and displays a confirmation with the correct row and column count.*

Steps:
1. Navigate to the file upload page
2. Select a valid .xlsx file with the required columns (ex. SKU, date, quantity, sales)
3. Click the upload button

Expected result: File accepted, confirmation shown with correct row and column count.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/ef0d7a7e-0dc6-4d93-a115-85fec7b21a07" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/8035f913-72dd-4a6b-976a-a1282b8faead" width="1000"/> |
| 3 | <img alt="SS3" src="https://github.com/user-attachments/assets/b3c91c9c-645d-4cad-b596-e6cea8523ef7" width="1000"/> |

Verdict: Pass

---

**TC-03 — Upload file with unsupported format**

*Given a file with an unsupported format (e.g. .pdf or .txt), when the user attempts to upload it, then the system rejects it and displays a clear error message.*

Steps:
1. Navigate to the file upload page
2. Select a file with an unsupported format (e.g. .pdf or .txt)
3. Click the upload button

Expected result: File rejected, error message displayed.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/ef0d7a7e-0dc6-4d93-a115-85fec7b21a07" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/a972fff0-e9f6-4967-ae9b-3778a902da9d" width="1000"/> |

Verdict: Fail. The file is rejected, but no error message is displayed.

---

### US-02 — Data Validation

**TC-04 — Validate file with all required columns and valid data**

*Given a file with all required columns and valid data types, when it is uploaded, then the system validates it successfully and marks it as ready for processing.*

Steps:
1. Navigate to the file upload page
2. Select a valid file with all required columns and correct data types
3. Click the upload button

Expected result: Validation passes, data marked as ready for processing.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/7fed72fe-03be-4288-a2cb-22405f3e67f8" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/70709aa1-99d2-47c5-8c98-4dbc1c5e61f4" width="1000"/> |

Verdict: Pass

---

**TC-05 — Validate file with missing required columns**

*Given a file missing one or more required columns, when it is uploaded, then the system rejects it and specifies which columns are missing.*

Steps:
1. Navigate to the file upload page
2. Select a file missing one or more required columns (e.g. no SKU column)
3. Click the upload button

Expected result: File rejected, missing columns listed in error message.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/7fed72fe-03be-4288-a2cb-22405f3e67f8" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/7ed49677-5245-4557-afa5-54559d7b410f" width="1000"/> |

Verdict: Pass. However, the error message is not being displayed correctly.

---

### US-03 — Store Validated Data

**TC-06 — Persist validated data after upload**

*Given a file that has passed validation, when the upload cycle completes, then the data is persisted and visible in the UI.*

Steps:
1. Upload valid sales and inventory data files
2. Wait for the upload cycle to complete
2. Navigate to the inventory page
4. Navigate to the predictions page (where sales data is displayed)
5. Check persisted data in the database (PostgreSQL)

Expected result: Data stored and visible in the UI.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/1379d8c3-6ebf-48a5-b82d-e70c7167978a" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/93c89269-59b1-49c9-ab38-0574598ea48b" width="1000"/> |
| 3 | <img alt="SS3" src="https://github.com/user-attachments/assets/2904ba5c-5d66-4ab0-a184-e72d9d6770ac" width="1000"/> |
| 4 | <img alt="SS4" src="https://github.com/user-attachments/assets/217e0171-a254-43ec-adcb-46c475dd910f" width="1000"/> |
| 5 | <img alt="SS5" src="https://github.com/user-attachments/assets/f7ddef0d-0414-4f3d-bb2f-09dec279be33" width="1000"/> |

Verdict: Pass

---

**TC-07 — Retrieve previously stored data**

*Given data that was previously stored, when the user navigates to the inventory or the predictions page, then the correct records are displayed without re-uploading.*

Steps:
1. Ensure data was previously uploaded and stored in a prior session
2. Run the frontend and backend servers
3. Log in to the website
4. Navigate to the inventory and predictions page without uploading any new files

Expected result: Previously stored data displayed correctly.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/368ae661-b812-4ee7-a0f7-3bd2c0704682" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/0f83acfd-5d3a-47ad-805c-882eb0968d6e" width="1000"/> |
| 3 | <img alt="SS3" src="https://github.com/user-attachments/assets/e54411c8-eab2-4b35-95e6-27002fcb7c3a" width="1000"/> |
| 4 | <img alt="SS4" src="https://github.com/user-attachments/assets/93c89269-59b1-49c9-ab38-0574598ea48b" width="1000"/> |
| 5 | <img alt="SS5" src="https://github.com/user-attachments/assets/2904ba5c-5d66-4ab0-a184-e72d9d6770ac" width="1000"/> |

Verdict: Pass

---

### US-04 — Demand Predictions

**TC-08 — Auto-generate predictions after successful upload**

*Given a file that passes validation and contains sufficient sales records, when the upload cycle completes, then the system automatically generates predictions and they are accessible on the predictions page.*

Steps:
1. Upload a valid file with sufficient sales records
2. Wait for the upload, validation, and processing cycle to complete
3. Navigate to the predictions page

Expected result: Predictions generated and visible on the predictions page without manual intervention.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/213785a0-9259-49d3-ad7b-71531870e54d" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/8b27e034-f00c-4d59-93d8-e431fc8e373b" width="1000"/> |
| 3 | <img alt="SS3" src="https://github.com/user-attachments/assets/dad99981-3a40-4b3b-a4ec-65e509ed7321" width="1000"/> |

Verdict: Pass

---

**TC-09 — Handle file with no sales records**

*Given a file that passes format validation but contains no sales records, when the upload completes, then the system displays a warning message instead of generating empty or broken predictions.*

Steps:
1. Upload a valid .csv or .xlsx file that contains only headers and no data rows
2. Wait for the upload cycle to complete

Expected result: Warning message displayed, no broken state.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/b6918be6-89f8-4245-9db2-d8a1ae99248d" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/a4e1ce61-e5c0-49b8-b9c6-86f16e4d6333" width="1000"/> |
| 3 | <img alt="SS3" src="https://github.com/user-attachments/assets/632993b2-e8c1-47bc-9d21-a126ac8c3a31" width="1000"/> |

Verdict: Pass. However, the warning/error message is not explicit about what caused the problem when generating predictions.

---

### US-05 — Forecast Chart View

**TC-10 — Display aggregated forecast chart by default**

*Given predictions exist, when the user opens the forecast chart, then the chart displays the aggregated demand forecast across all SKUs by default.*

Steps:
1. Ensure predictions have been generated
2. Navigate to the forecast chart page

Expected result: Chart displays the aggregated demand forecast across all SKUs without any SKU selection required.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/8b27e034-f00c-4d59-93d8-e431fc8e373b" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/d4834915-c8c1-455e-8849-6955b71ddfb1" width="1000"/> |

Verdict: Pass

---

**TC-11 — Render forecast chart for a SKU with predictions**

*Given predictions exist, when the user opens the forecast chart and selects a SKU from the dropdown, then a line chart showing forecasted demand over 90 days is displayed.*

Steps:
1. Ensure predictions have been generated
2. Navigate to the forecast chart page
3. Select a SKU from the dropdown

Expected result: Line chart rendered with correct data for selected SKU.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/8b27e034-f00c-4d59-93d8-e431fc8e373b" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/5335e8f0-a93a-4075-ad11-30977311c5ba" width="1000"/> |
| 3 | <img alt="SS3" src="https://github.com/user-attachments/assets/c46afb93-b9d6-4e63-b719-d9de91e32002" width="1000"/> |

Verdict: Pass

---

### US-06 — Inventory Table View

**TC-12 — Display all SKUs in the inventory page**

*Given inventory data has been uploaded, when the user opens the inventory page, then all records are displayed with the correct columns and values.*

Steps:
1. Ensure an inventory file has been uploaded
2. Navigate to the inventory table page

Expected result: Table displays all records with correct values across all columns (date, item ID, store ID, inventory on hand, inventory available, lead time, unit cost, reorder quantity).

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/b7c5a5b2-b20a-473e-9ae3-a300b251f8ba" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/75e210dc-afe1-4da7-88ce-018cbaa1fe5d" width="1000"/> |

Verdict: Pass

---

**TC-13 — Filter inventory table by item ID**

*Given the inventory table is loaded, when the user types an item ID in the search field, then the table filters results in real time to show only matching records.*

Steps:
1. Navigate to the inventory table page
2. Type a known item ID in the search field

Expected result: Table filters in real time and displays only records matching the item ID.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/e51e72de-4b87-446a-99c4-b8e0b61db5a8" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/12f64655-553b-4a20-b1f6-717bd987a9a5" width="1000"/> |

Verdict: Pass

---

### US-07 — Decision Dashboard

**TC-14 — Display KPIs and charts with data loaded**
 
*Given that sales and inventory have been uploaded, and that the predictions have been generated, when the user opens the dashboard, then all four KPI cards and all charts display correct data.*

Steps:
1. Ensure sales and inventory have been uploaded, and predictions have been generated
2. Navigate to the dashboard

Expected result: All four KPI cards show values and both charts render with correct data.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/1379d8c3-6ebf-48a5-b82d-e70c7167978a" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/08a8eb4a-4999-4ffc-b40f-a44a6f9b1e6b" width="1000"/> |

Verdict: Pass

---

**TC-15 — Display empty state messages when no data is loaded**

*Given no data has been uploaded, when the user opens the dashboard, then each section displays an orientative message guiding the user to upload the required file.*

Steps:
1. Ensure no sales, inventory, or predictions data has been uploaded
2. Navigate to the dashboard

Expected result: All sections display orientative empty state messages instead of blank or broken content.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/9de31d31-1bf2-4412-bc6f-e789163bfd23" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/fa62f7f4-cd6e-42af-9511-4c939a445a3c" width="1000"/> |

Verdict: Pass

---

## 2.2 Bug Reports

Bugs found during test execution are reported as issues in the project backlog.

| Bug ID | Related TC | Description | Status |
|--------|-----------|-------------|--------|
| BUG-01 | TC-03 | File with unsupported format is rejected but no error message is displayed to the user | Open |
| BUG-02 | TC-05 | Missing columns error message is displayed but not rendered correctly| Open |

> Note: TC-05 verdict is Pass since the system correctly rejected the file and identified the missing columns. BUG-02 is reported separately as a low-severity cosmetic issue given that the error message content is correct but its presentation is not acceptable.

## 2.3 Execution Summary

| Total TC Designed | Total TC Executed | TC Passed | TC Failed | Bugs Reported |
|-------------------|-------------------|-----------|-----------|---------------|
| 15 | 15 | 14 | 1 | 2 |

Traceability: Each test case maps to one acceptance criterion of a user story planned for Sprint 1. Bugs in section 2.2 reference the TC ID that triggered them and are linked as issues to their corresponding user story in GitHub Projects.

## 3. Software Quality

### 3.1 Naming Standards

**Standard adopted:**

The project applies two naming conventions depending on the technology layer.

In the Python backend, PEP 8 is followed. Functions and variables use `snake_case` (for example: `run_prophet_background`, `validate_sales_dataframe`, `load_data`, `build_holidays`). Classes use `PascalCase` (for example: `ValidationResult`, `SalesTransaction`, `InventorySnapshot`, `InventoryAnalysis`). Constants are declared in `UPPER_SNAKE_CASE` (for example: `PLOTS_DIR`, `DATABASE_URL`). Files and modules also follow `snake_case` (for example: `prophet_demand_forecast.py`, `inventory_analysis.py`, `database.py`).

In the TypeScript/React frontend, the standard React ecosystem convention is followed. Components and their files use `PascalCase` (for example: `ForecastChart.tsx`, `InventoryTable.tsx`, `StatusBadge.tsx`, `AppSidebar`). Next.js pages follow `kebab-case` for route directories (`data-ingestion/`, `dashboard/`, `predictions/`) with `page.tsx` as the entry file. Functions, hooks, and local variables use `camelCase` (for example: `getSales`, `getSalesRange`, `navItems`, `changeType`). TypeScript interfaces follow `PascalCase` (for example: `KpiCardProps`).

Database tables and columns follow `snake_case`, consistent with PostgreSQL and SQLAlchemy conventions (for example: `sales_transaction`, `inventory_snapshot`, `units_sold`, `lead_time_days`, `stockout_flag`).

**Justification:**

PEP 8 was adopted for Python because it is the official standard of the Python Software Foundation and is the same convention followed by the project's core libraries such as FastAPI, SQLAlchemy, and Prophet, which means the project's own code reads consistently alongside third-party code. For the frontend, `PascalCase` for components and `camelCase` for functions is the convention enforced by React itself, and following it avoids inconsistencies when working with libraries like shadcn/ui and Recharts, whose documentation and examples use exactly these patterns.

This naming standard is not only a manual guideline but is also enforced by the static analysis tools (Flake8) described in section 3.2, ensuring that any deviation from these conventions is flagged during development

**References:**
- PEP 8: https://peps.python.org/pep-0008/
- React – Naming components: https://react.dev/learn/your-first-component
- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html

---

## 3.2 Static Code Analysis

### Tool(s) used:

- **nbQA (Notebook Quality Assurance):** An adapter to run industry-standard code quality tools directly on `.ipynb` files.  
- **Flake8:** A linter used to verify coding standards, naming conventions, and logical errors.  
- **Black:** A deterministic code formatter used for automatic styling and PEP 8 compliance.  

### Justification:

nbQA was selected because the project is primarily developed in Google Colab and Jupyter Notebook environments. Black was included to secure additional points for automatic correction of aesthetic errors, ensuring a consistent style across the team. Flake8 was implemented to enforce naming standards and code structure according to community best practices (PEP 8).  

This combination guarantees that the code is not only functional but also maintainable and professional.

### Configuration applied:

The tools are integrated into both the local and cloud-based development workflows:

#### Local Development (VS Code):

Tools are integrated via official extensions. The **"Format on Save"** feature is enabled using Black, ensuring constant automatic correction.

#### Cloud Development (Google Colab):

Execution commands are included using nbQA to maintain static analysis consistency during cloud runs.

#### Strict Mode:

A strict configuration was applied using Black (default 88-character line limit). Flake8 is executed to flag critical import errors and style deviations, specifically targeting naming convention enforcement to ensure a clean and professional codebase prior to every delivery.

## How to Use the Tools

### 1. Manual Execution (Google Colab / Terminal)

#### Step 1: Install Dependencies

Before anything else, install the project dependencies:

`pip install -r requirements.txt`

#### Step 2: Install the Black Formatter Extension (VS Code)

1. Open Visual Studio Code  
2. Go to the Extensions panel (left sidebar or press `Ctrl + Shift + X`)  
3. In the search bar, type **Black Formatter**  
4. Install the extension published by **Microsoft**

#### Step 3: Run Static Analysis and Formatting

To run the tools across the repository, execute the following commands in your terminal or inside a notebook cell:

**Automatic formatting (aesthetic correction):**

`nbqa black .`

**Check naming standards and logical errors:**

`nbqa flake8 . --ignore=E402,E203`

---

### 2. Live Operation (Visual Studio Code)

To maximize efficiency and ensure continuous compliance, the project relies on automatic correction during local development.

By installing the official **Black Formatter** extension in VS Code and enabling the **Format On Save** setting, the code is automatically analyzed and reformatted every time a developer saves a file (`Ctrl + S`).

---

### Live Operation Demonstration

When a poorly structured or messy file is saved, **Black** instantly reorganizes:

- Spacing  
- Line breaks  
- Indentation  

This ensures the code always meets the project's strict quality and style standards without requiring manual intervention.

<img width="907" height="331" alt="image" src="https://github.com/user-attachments/assets/719abdbc-2821-4984-aa99-fa7d8c6fc8d0" />

<img width="846" height="759" alt="image" src="https://github.com/user-attachments/assets/468276eb-c78e-4da9-b1a9-db92f37aca4f" />




## 3.3 Extras 

## Branching Strategy

### Sprint 1 Context
During the initial sprint, branching naming was flexible to facilitate rapid backend and frontend integration. Branches like 'fullstack-v1' were merged directly into main to establish the core architecture.

### GitHub Flow (Effective Sprint 2)
Starting from Sprint 2, the team officially adopts GitHub Flow to ensure the 'main' branch remains stable.

#### Core Principles:
* Main Branch: Always contains production-ready, stable code.
* Short-lived Branches: All work occurs in dedicated branches created from main.
* Pull Requests (PR): Integration requires at least one peer review and approval before merging.

#### Naming Conventions:
* feature/short-description: For new functionalities.
* fix/short-description: For bug fixes.
* chore/short-description: For non-functional tasks like configuration or documentation.

#### Standard Workflow:
1. Update local 'main' before creating a branch.
2. Create branch following the naming convention.
3. Commit with descriptive messages.
4. Open a PR to 'main' when work is complete.
5. Merge and delete the branch after approval.

## CI/CD Pipeline Enhancement

As part of the project evolution, a Continuous Integration (CI) pipeline was enhanced using GitHub Actions to ensure automated validation of both backend and frontend components on every code update.

### Enhancement Description

The CI pipeline was improved to support the current project architecture and technology stack, ensuring compatibility and correct dependency management across all modules.

### Improvements Implemented

* Backend integration: Dependency management was standardized by aligning the requirements.txt file with the backend structure, enabling proper installation and validation of Python services.
* Frontend integration: The execution environment was upgraded to Node.js 20 to ensure full compatibility with Next.js 16 and modern frontend tooling.
* End-to-end validation: The pipeline now verifies:
  - Backend application initialization (FastAPI)
  - Dependency installation
  - Frontend build process (Next.js)

### Results

* Automated validation of the full stack on each push.
* Increased reliability of deployments by detecting issues early.
* Consistent execution environment between local development and CI.

### Value Added

This enhancement strengthens the development workflow by introducing a robust CI process that improves code quality, reduces integration errors, and supports scalable team collaboration.

# 4. Sprint 1 Development

## 4.1 Sprint Goal

Deliver an end‑to‑end MVP that ingests sales and inventory data, validates and stores it in the database, automatically generates 90‑day SKU‑level demand forecasts, and exposes these results through interactive dashboard views (forecast chart and inventory table) so analysts and business users can explore data and predictions without manual configuration. 

## 4.2 Sprint 1 — Functional Compliance Report
 
## Introduction
 
This section summarizes the planned functionalities for **Sprint 1** of the MVP, evaluates the implementation status of each user story against its acceptance criteria, and reviews how development tools were used throughout the sprint. The MVP 1 focuses on building a demand forecasting platform that allows data analysts and business users to upload sales and inventory data, automatically validate it, persist it, generate predictions using a time-series model (Prophet), and visualize the results through an interactive dashboard and charts.
 
---
 
## Sprint 1 User Stories Overview
 
|  |  |
|:-----:|:------:|
|  | <img width="1000" alt="image" src="https://github.com/user-attachments/assets/d09f2433-3a71-41fe-81b2-f492086e4fd9" /> |

> *Overview table of all User Stories planned for Sprint 1, including their IDs, descriptions, and status.*
 
---
 
## US-01 — File Upload
 
> **As a data analyst, I want to upload historical data files in CSV or Excel format so that the system can process and store them for prediction generation.**
 
### Acceptance Criteria
 
- [x] The system accepts both `.csv` and `.xlsx` file formats
- [x] Uploaded data is correctly parsed and stored in the database
- [x] The system returns a confirmation with the number of rows and columns successfully processed
- [x] The system restricts file selection to supported formats (`.csv`, `.xlsx`, `.xls`) and displays a clear error message if the file is unsupported or empty
 
### Implementation Status: ✅ Implemented
 
### Explanation
 
The file upload feature was successfully implemented. The application provides a dedicated upload interface where users can submit either a **Sales file** or an **Inventory file** in CSV or Excel format. Once a file is selected, the backend immediately begins parsing and processing the data, storing it in the database and initiating model training, all in the background, allowing the user to continue navigating the application without interruption. Upon completion of the processing pipeline, predictions become available on the Predictions page.
 

| Order | Description | Result |
|:-----:|:------------|:------:|
| 1 | The upload section of the application, where users can select and submit a Sales or Inventory file. | <img src="https://github.com/user-attachments/assets/7014d262-bb2e-4f80-98bc-df4f5e9705f8" width="1000"/> |
| 2 | After a file is selected, the system displays the upload state and begins background processing. | <img src="https://github.com/user-attachments/assets/5ea8cc8a-37c2-4c40-a86e-0d0331db9288" width="1000"/> |
| 3 | The backend parses the uploaded data, stores it in the database, and initiates model training asynchronously. | <img src="https://github.com/user-attachments/assets/a7402198-06da-4c44-b35a-b3feee322569" width="1000"/> |
| 4 | Once processing is complete, the Predictions page displays the generated forecasts. | <img src="https://github.com/user-attachments/assets/f14a79b8-a6ab-4096-acb2-b6f6af0aa53a" width="1000"/> |
| 5 | Detailed prediction results after a successful sales file upload. | <img src="https://github.com/user-attachments/assets/8883a111-3955-4559-b3c2-385d6a67e677" width="1000"/> |
---
 
## US-02 — Data Validation
 
> **As a data analyst, I want the system to automatically validate uploaded data so that only clean and complete data is used for predictions.**
 
### Acceptance Criteria
 
- [x] The system checks for required columns (SKU, date, quantity, sales) and rejects files where they are missing
- [x] Missing values are handled according to defined rules (filled or dropped) — **however**, the frontend does not currently display how many rows were affected
- [x] Validated data is automatically passed to the model for processing without manual intervention
 
### Implementation Status: ⚠️ Almost Fully Implemented
 
### Explanation
 
The core data validation logic is functional. When a user uploads a file that is missing required columns (SKU, date, quantity, or sales), the system correctly rejects it and displays an appropriate error message. Missing values in required fields are handled during the data ingestion step by dropping affected rows, and any remaining NaN values in numeric columns are imputed with zero during model training. The validated dataset is automatically forwarded to the forecasting pipeline without any manual intervention.
 
One criterion is not fully met:
 
- **Row impact summary:** While missing values are handled internally, the frontend does not inform the user how many rows were dropped or modified during the validation step.
 

| Order | Description | Result |
|:-----:|:------------|:------:|
| 1 | Error message displayed when the uploaded file does not contain the required columns (SKU, date, quantity, sales). | <img src="https://github.com/user-attachments/assets/64dc7299-3e11-46ed-9ad0-7a14df90c12c" width="1000"/> 
 
---
 
## US-03 — Data Persistence
 
> **As a data analyst, I want validated data to be persisted in the database so that it can be reused across sessions without re-uploading.**
 
### Acceptance Criteria
 
- [x] Validated data is stored in the database after a successful upload and validation cycle
- [x] Stored data can be retrieved correctly in subsequent sessions
- [x] No data loss occurs during the storage process
 
### Implementation Status: ✅ Implemented
 
### Explanation
 
Data persistence is fully implemented. After a file passes validation, the API uses SQLAlchemy bulk inserts to write all valid records into the corresponding PostgreSQL tables (`SalesTransaction`, `InventorySnapshot`, and `Prediction`). The entire write operation is performed in a single transaction, which prevents partial writes and ensures data consistency. Previously uploaded data is replaced only upon a new successful validation cycle, preserving integrity at all times. Persisted data is accessible in subsequent sessions through dedicated read endpoints (`/api/sales`, `/api/inventory`, `/api/predictions`), eliminating the need for the user to re-upload files between sessions.
 
 
| Order | Description | Result |
|:-----:|:------------|:------:|
| 1 | Overview of the SQLAlchemy models used to define and manage the database tables. | <img src="https://github.com/user-attachments/assets/4cc81bde-8dad-434b-9990-22970a14568e" width="1000"/> |
| 2 | Script responsible for initializing and creating the PostgreSQL database schema. | <img src="https://github.com/user-attachments/assets/173a1067-335e-4dbc-b960-c321d0232b25" width="1000"/> |
| 3 | Code example: Upload sales endpoint, parsing file into dataframe, validating and cleaning and storing it in the table DataSource. | <img src="https://github.com/user-attachments/assets/7bc88a16-75c7-4432-a1aa-e278cfa5ef84" width="1000"/> |
---
 
## US-04 — Demand Prediction
 
> **As a data analyst, I want the system to automatically generate demand predictions after data is uploaded so that I can access forecasts without manual configuration.**
 
### Acceptance Criteria
 
- [x] The system triggers the prediction model automatically after a successful data upload and validation
- [x] Predictions are generated per SKU with a 90-day horizon, grouped by month
- [x] Results are stored and accessible through the dashboard once the process completes
- [ ] The system handles SKUs with limited historical data without crashing, and notifies the user if a SKU could not be forecasted
 
### Implementation Status: ⚠️ Partially Implemented
 
### Explanation
 
The demand prediction functionality is largely implemented. Immediately after a successful sales file upload and validation, the system automatically triggers a **Prophet-based** forecasting pipeline. The backend generates per-SKU demand forecasts covering a **90-day horizon** and stores the results in the `Prediction` table. These forecasts are then surfaced on the frontend predictions dashboard via the API.
 
The training loop is robust to SKUs with limited or problematic historical data, failing SKUs are skipped without crashing the pipeline. However, one acceptance criterion is not yet met:
 
- **Missing failure notifications:** When a SKU cannot be forecasted (e.g., due to insufficient data), no user-facing notification is generated. The user is not informed which SKUs were excluded from the forecast.

| Order | Description | Result |
|:-----:|:------------|:------:|
| 1 | Backend code showing the Prophet-based model and evaluation| <img width="1000" alt="image" src="https://github.com/user-attachments/assets/712ae806-7cac-48e2-9a04-842c9d0cc379" /> |
| 2 |The dashboard displaying generated demand forecasts per SKU after a successful data upload and processing cycle. Note: both a sales CSV and an inventory CSV must be uploaded for the full dashboard to populate. | <img width="1000" alt="Screenshot 2026-03-23 195251" src="https://github.com/user-attachments/assets/be8561c2-e365-4929-8a23-04fcf46808fa" /> |
 
---
 
## US-05 — Forecast Chart View
 
> **As a business owner, I want to visualize demand predictions in interactive charts so that I can identify trends and anticipate future sales performance.**
 
### Acceptance Criteria
 
- [x] The dashboard displays a line chart showing forecasted demand over the 90-day horizon
- [x] The user can select a specific SKU from a dropdown and the chart updates accordingly
- [x] The X-axis shows dates and the Y-axis shows forecasted quantity
- [x] The chart displays a "No data available" message if no forecast exists for the selected SKU
 
### Implementation Status: ✅ Implemented
 
### Explanation
 
The forecast chart view is fully implemented. The Predictions dashboard provides an interactive line chart that combines historical sales data and model-generated forecasts in a single view, covering the full 90-day prediction horizon. Users can switch between an **aggregated view** of all SKUs and a **per-SKU view** using a dropdown selector; selecting a SKU immediately updates the chart to display only that product's forecast. The X-axis displays calendar dates, and the Y-axis represents forecasted quantities, making it straightforward to identify demand peaks, trends, and seasonal patterns. When no forecast data is available — for example, before any file has been uploaded — the page displays a clear **"No predictions available"** message, guiding the user to upload data before accessing visualizations.
 
| Order | Description | Result |
|:-----:|:------------|:------:|
| 1 | The main dashboard showing an aggregated demand forecast chart across all SKUs over the 90-day horizon. | <img src="https://github.com/user-attachments/assets/99b3ae2b-7db3-4080-8591-77e25a8b460c" width="1000"/> |
| 2 | The Predictions page displaying the combined chart for all SKUs, including historical sales and model forecasts. | <img src="https://github.com/user-attachments/assets/bbecfc43-bb89-4f03-967f-2f3955b17f9d" width="1000"/> |
| 3 | The Predictions page showing a filtered chart for a single selected SKU, updated dynamically via the dropdown selector. | <img src="https://github.com/user-attachments/assets/58144d4b-2dfb-4f90-aaac-71f97725407d" width="1000"/> |
---
 
## US-06 — Inventory Table View (Updated)
 
> **As an inventory manager, I want to see current inventory data in a table so that I can quickly review stock levels, lead times, and reorder information per SKU.**
 
### Acceptance Criteria
 
- [x] The table displays all SKUs with their date (last updated), store, inventory on hand, inventory available, lead time, unit cost, and reorder quantity.
- [x] The table supports real-time filtering by item ID.
 
### Implementation Status: ✅ Implemented
 
### Explanation
 
The Inventory page currently renders a responsive, desktop-friendly table that lists all SKUs with the required operational fields: item ID, store, current stock, available stock, reorder point, lead time (days), unit cost, and last updated date. The view also includes a stock status badge (OK/Low/Critical) to quickly identify items that need attention, but this is still pending to be developed in sprint 02 . Real-time filtering by item ID is implemented, ensuring fast lookup of specific SKUs. 
 

| Order | Description | Result |
|:-----:|:------------|:------:|
| 1 | The Inventory page displaying all SKUs with operational fields such as item ID, store, inventory on hand, available stock, reorder point, lead time, unit cost, and last updated date. | <img src="https://github.com/user-attachments/assets/4881d5fb-bafc-47b7-9be8-6f07a1965b51" width="1000"/> |
 
---
 
## US-07 — Executive Dashboard View
 
> **As a business owner, I want to see a dashboard summarizing sales, inventory, and demand forecasts so that I can monitor business status and make informed decisions in one place.**
 
### Acceptance Criteria
 
- [x] The dashboard displays four KPI cards: current month sales, total units in stock, forecasted SKUs, and active alerts.
- [x] The dashboard displays a “Top 5 SKUs by forecasted demand” chart and a “Top 8 SKUs by current stock” chart.
- [x] The dashboard displays an inventory alerts table and a sales distribution by category chart.
- [x] Sections with no data display guidance messages prompting users to upload the required files.
 
### Implementation Status: ✅ Implemented
 
### Explanation
 
The dashboard provides a complete business overview through key components:
 
- **KPI Cards:** The `KpiCardsGrid` component displays four key metrics: current month sales, total stock units, forecasted SKUs, and active alerts.
- **Top SKUs Charts:** `SalesForecastChart` shows the top 5 SKUs by forecasted demand (based on 90-day predictions), while `InventoryChart` displays the top 8 SKUs by current stock vs reorder point.
- **Alerts & Distribution:** `AlertsTable` lists inventory alerts (critical, low, excess), and `CategoryDistributionChart` visualizes sales distribution by category (Only the table is displayed; data will be shown in sprint02).
- **No Data Handling:** Each section shows clear guidance messages (e.g., prompting users to upload sales or inventory data) when no data is available.

## 4.3 Technical Management — Development Tools
 
### Git & Version Control
 
The team made use of **GitHub** to manage source code versioning and facilitate parallel development throughout Sprint 1. The workflow followed these practices:
 
- **Feature branches** were used to separate backend and frontend development, allowing both workstreams to proceed simultaneously without conflicts.
- A dedicated **full-stack integration branch** was used to merge both streams before a final Pull Request to `main`.
- **Commits** were written with clear, descriptive messages to document the development progress.
- **Pull Requests** and **merge reviews** were used to consolidate work and validate changes before they reached the main branch.
 
> **Note:** No formal branching strategy convention (Gitflow or trunk-based development) was applied during Sprint 1. A standardized branching convention is planned for adoption starting in Sprint 2.
 
---
 
## MVP Code Completeness
 
All source code corresponding to the Sprint 1 MVP is consolidated in the **`main` branch** of the repository. This includes:
 
- The backend API (data ingestion, validation, persistence, and prediction pipeline)
- The frontend application (upload interface, dashboard, predictions page, and inventory table)
- Database schema and model definitions
 
The repository reflects the complete, deployable state of the Sprint 1 deliverable.
 
---
 
# 5. Sprint Development

## 5.1 Repository and Backlog

Here are the links for the repository's source code and the project backlog:
* [Github Repository](https://github.com/Bosnape/Oceanic-Demand-Forecast)
* [Updated Backlog - Sprint 1 closed](https://github.com/users/Bosnape/projects/4/views/1)

## 5.2 Weekly Meetings

The weekly meetings with the Product Owner for this Sprint are listed [here](https://github.com/Bosnape/Oceanic-Demand-Forecast/wiki/Weekly-meetings).
