# 1. Business Case

## 1.1 Business Description

*Brief description of the business being worked on.*

## 1.2 Mission and Vision

**Mission**

*...*

**Vision**

*...*

## 1.3 Market Analysis

### Market Research

*...*

### Market Segmentation

*...*

### Target Customers

*...*

## 1.4 Product / Service

### Product / Service Description

*...*

### Value Proposition

*...*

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

Expected Result: File accepted, confirmation shown with correct row and column count.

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

Expected Result: File accepted, confirmation shown with correct row and column count.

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

Expected Result: File rejected, error message displayed.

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

Expected Result: Validation passes, data marked as ready for processing.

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

Expected Result: File rejected, missing columns listed in error message.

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

Expected Result: Data stored and visible in the UI.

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

*Given data that was previously stored, when the user navigates to the inventory table, then the correct records are displayed without re-uploading.*

Steps:
1. Ensure data was previously uploaded and stored in a prior session
2. Run the frontend and backend servers
3. Log in to the website
4. Navigate to the inventory and predictions page without uploading any new files

Expected Result: Previously stored data displayed correctly.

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

*Given a file that passes validation and contains sufficient sales records, when the upload cycle completes, then the system automatically generates predictions and they are accessible on the dashboard and predictions page.*

Steps:
1. Upload a valid file with sufficient sales records
2. Wait for the upload, validation, and processing cycle to complete
3. Navigate to the dashboard and predictions page

Expected Result: Predictions generated and visible on the dashboard and predictions page without manual intervention.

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

Expected Result: Warning message displayed, no broken state.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/b6918be6-89f8-4245-9db2-d8a1ae99248d" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/a4e1ce61-e5c0-49b8-b9c6-86f16e4d6333" width="1000"/> |
| 3 | <img alt="SS3" src="https://github.com/user-attachments/assets/632993b2-e8c1-47bc-9d21-a126ac8c3a31" width="1000"/> |

Verdict: Pass. However, the warning/error message is not explicit about what caused the problem when generating predictions.

---

### US-05 — Forecast Chart View

**TC-10 — Render forecast chart for a SKU with predictions**

*Given predictions exist, when the user opens the forecast chart and selects a SKU from the dropdown, then a line chart showing forecasted demand over 90 days is displayed.*

Steps:
1. Ensure predictions have been generated
2. Navigate to the forecast chart page
3. Select a SKU from the dropdown

Expected Result: Line chart rendered with correct data for selected SKU.

Evidence:

| Order | Result |
|:-----:|:------:|
| 1 | <img alt="SS1" src="https://github.com/user-attachments/assets/ef9f6fbd-e802-4afa-9a47-66f699079cd5" width="1000"/> |
| 2 | <img alt="SS2" src="https://github.com/user-attachments/assets/5335e8f0-a93a-4075-ad11-30977311c5ba" width="1000"/> |
| 3 | <img alt="SS3" src="https://github.com/user-attachments/assets/c46afb93-b9d6-4e63-b719-d9de91e32002" width="1000"/> |

Verdict: Pass

---

**TC-11 — Display empty state for SKU with no forecast**

*Given a SKU with no forecast data, when the user selects it from the dropdown, then the chart displays a "No data available" message instead of an empty or broken chart.*

Steps:
1. Navigate to the forecast chart page
2. Select a SKU that has no associated forecast data from the dropdown

Expected Result: "No data available" message shown.

Evidence:

![TC-11 screenshot](#)

Verdict: Pass / Fail

---

### US-06 — Inventory Table View

**TC-12 — Display all SKUs in inventory table**

*Given inventory data and predictions exist, when the user opens the inventory table, then all SKUs are displayed with their current stock and next month's forecasted demand.*

Steps:
1. Ensure inventory data and predictions have been generated
2. Navigate to the inventory table page

Expected Result: Table shows all SKUs with correct current stock and forecasted demand values.

Evidence:

![TC-12 screenshot](#)

Verdict: Pass / Fail

---

**TC-13 — Highlight at-risk SKUs in inventory table**

*Given a SKU where current stock is below next month's forecasted demand, when the table loads, then that row is visually highlighted to indicate risk.*

Steps:
1. Ensure at least one SKU has current stock below its next month forecasted demand
2. Navigate to the inventory table page

Expected Result: At-risk rows visually highlighted.

Evidence:

![TC-13 screenshot](#)

Verdict: Pass / Fail

---

### US-07 — Monthly Forecast View

**TC-14 — Display monthly forecast grouped by month**

*Given predictions exist, when the user opens the monthly forecast view, then demand values are displayed grouped by month with labels for month and expected quantity.*

Steps:
1. Ensure predictions have been generated
2. Navigate to the monthly forecast view

Expected Result: Forecast grouped by month, correctly labeled with month and expected quantity.

Evidence:

![TC-14 screenshot](#)

Verdict: Pass / Fail

---

**TC-15 — Display empty state when no data has been uploaded**

*Given no data has been uploaded, when the user opens the monthly forecast view, then the system displays an empty state message instead of a blank or broken view.*

Steps:
1. Ensure no data has been uploaded to the system
2. Navigate to the monthly forecast view

Expected Result: Empty state message displayed.

Evidence:

![TC-15 screenshot](#)

Verdict: Pass / Fail

---

## 2.2 Bug Reports

Bugs found during test execution are reported as issues in the project backlog.

| Bug ID | Related TC | Description | Status |
|--------|-----------|-------------|--------|
| BUG-01 | TC-XX | ... | Open / Closed |

## 2.3 Execution Summary

| Total TC Designed | Total TC Executed | TC Passed | TC Failed | Bugs Reported |
|-------------------|-------------------|-----------|-----------|---------------|
| 15 | X | X | X | X |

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

**References:**
- PEP 8: https://peps.python.org/pep-0008/
- React – Naming components: https://react.dev/learn/your-first-component
- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html

---

### 3.2 Static Code Analysis

**Tool(s) used:**

No static code analysis tools are configured in this Sprint. The frontend `package.json` declares the script `"lint": "eslint ."`, but ESLint is not installed in the development dependencies and no configuration file exists (`.eslintrc`, `eslint.config.js`, or similar). The backend `requirements.txt` does not include any static analysis library such as Flake8, Pylint, or equivalent.

**Justification:**

During Sprint 1 the team focused on building the core system functionality: file uploads, the data pipeline, the Prophet forecasting model, and the main frontend views. The integration of static analysis tools is identified as a pending task to be addressed in the next sprint, once the codebase is more stable and no longer subject to frequent architectural changes.

**Configuration applied:**

Not applicable for this sprint. Static analysis tools will be incorporated and documented in the next delivery.

## 3.3 Extras

### Branching Strategy

**Strategy adopted:** *...*

**Justification:** *...*

### Continuous Integration Pipeline

*Description of the pipeline, what it automates, and how it is connected to the repository.*

# 4. Sprint 1 Development

## 4.1 Sprint Goal

*Sprint 1 goal statement.*

## 4.2 Functional Compliance

*Description of which user stories planned for Sprint 1 were implemented and whether they were completed correctly in the MVP.*

## 4.3 Technical Development Management

*Description of how Git and other development tools were used throughout the sprint. Notes on repository structure, branch usage, pull requests, and any relevant technical decisions made during development.*

# 5. Sprint Development

## 5.1 Repository and Backlog

Here are the links for the repository's source code and the project backlog:
* [Github Repository](https://github.com/Bosnape/Oceanic-Demand-Forecast)
* [Updated Backlog - Sprint 1 closed](https://github.com/users/Bosnape/projects/4/views/1)

## 5.2 Weekly Meetings

The weekly meetings with the Product Owner for this Sprint are listed [here](https://github.com/Bosnape/Oceanic-Demand-Forecast/wiki/Weekly-meetings).
