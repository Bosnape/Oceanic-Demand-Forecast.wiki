# 1. Business Case - Oceanic Demand Forecast

## 1.1 Finance

### 1.1.1 Pre-Operational Budget

The pre-operational budget for the **Oceanic Demand Forecast** project is estimated at **$42,216,000 COP**, based on junior development hours.

#### Step 1: Estimate hours per module

| Module | Estimated Hours (Junior) |
|--------|--------------------------|
| Machine Learning (Prophet, models) | 220 hours |
| Backend (API, DB, validation) | 280 hours |
| Frontend (Next.js, UI components) | 260 hours |
| Integration and testing | 180 hours |
| **Total development hours** | **940 hours** |

#### Step 2: Calculate required personnel

| Concept | Calculation |
|-----------|-------------|
| Total hours | 940 hours |
| Project duration | 2 months (352 hrs/person) |
| Required personnel | 940 ÷ 352 = **2.67** → **3 people** |

> *Note: For safety and to meet deadlines, we use 4 developers working in parallel.*

#### Junior Hourly Cost Calculation

| Role | Cost/hour | Hours | Subtotal |
|-----|------------|-------|----------|
| Development (940 hrs) | $28,400 | 940 | $26,676,000 |
| **Total Personnel** | | 940 | **$26,676,000** |

> *With 4 people working for 2 months (704 available hours), the project is completed in less time.*

| CATEGORY | UNIT | UNIT COST | QUANTITY | SUBTOTAL |
|--------|--------|-----------------|----------|----------|
| **PERSONNEL** | hour | | 940 | $26,676,000 |
| Development (ML + Backend + Frontend + Testing) | hour | $28,400 | 940 | $26,676,000 |
| **EQUIPMENT** | unit | | 4 | $8,000,000 |
| Development laptops | unit | $2,000,000 | 4 | $8,000,000 |
| **DIGITAL LICENSES** | package | | | $3,500,000 |
| Development and design tools | package | $3,500,000 | 1 | $3,500,000 |
| **TRANSPORTATION** | trip/meeting | $70,000 | 12 | $840,000 |
| In-person meetings and travel | trip | $70,000 | 12 | $840,000 |
| **INTELLECTUAL PROPERTY REGISTRATION** | process | $1,800,000 | 1 | $1,800,000 |
| Trademark registration | process | $1,800,000 | 1 | $1,800,000 |
| **MARKETING** | campaign | $700,000 | 2 | $1,400,000 |
| Launch campaigns | campaign | $700,000 | 2 | $1,400,000 |
| | | | | |
| **TOTAL** | | | | **$42,216,000** |

> **Note:** The largest investment corresponds to personnel, as the project requires analysis, design, development, testing, documentation, and system validation activities.  
>  
> **Hours detail:** 2 months x 22 days/month x 8 hours/day = 352 hours per person (full-time).

---

### 1.1.2. Fixed Costs

For the operational phase of Oceanic Demand Forecast, estimated monthly fixed costs are **$5,150,000 COP**.

| Item | Monthly Value |
|-------|---------------|
| Cloud hosting and server | $400,000 |
| Maintenance and technical support | $2,500,000 |
| Renewal of licenses and digital tools | $350,000 |
| Internet and operational services | $200,000 |
| Advertising and digital marketing | $500,000 |
| Administration and operations | $1,200,000 |
| **Total monthly fixed costs** | **$5,150,000** |

---

### 1.1.3 Variable Costs

An approximate variable cost of **$90,000 COP per client** is projected.

| Item | Value per unit or client |
|-------|---------------------------|
| Additional customer support | $25,000 |
| Additional data storage | $15,000 |
| Notifications and automated reminders | $10,000 |
| Client onboarding or training | $40,000 |
| **Estimated variable cost per client** | **$90,000** |

This structure allows estimating the financial behavior of the project as the number of clients increases.

---

### 1.1.4. Financial Summary

| Concept | Value |
|----------|-------|
| Pre-Operational Investment | $42,216,000 COP |
| Monthly Fixed Costs | $5,150,000 COP |
| Variable Cost per Client | $90,000 COP |

### Break-even Point

Considering a subscription price of **$250,000 COP/month per client**:
- **Minimum clients to cover fixed costs:** 32  
- **Margin per client after variable costs:** $160,000  

---

## 1.1.5 Conclusions

The pre-operational budget of **$42,216,000 COP** enables the development of a functional MVP with full demand forecasting capabilities.

Monthly operating costs of **$5,150,000 COP** in fixed costs plus **$90,000 COP** per client position the product with a scalable and profitable business model starting from client number 32.

## 1.2 Risks

### 1.2.1 Risk Inventory

| Code | Name | Description |
|------|------|-------------|
| R1 | Insufficient or low-quality data | Historical data uploaded by SMEs may be incomplete, inconsistent, or not representative of real demand patterns, directly affecting the accuracy of Prophet forecasts. |
| R2 | Poor model selection | The Prophet model may not adjust well to the real demand behavior of certain SKUs, particularly those with irregular or very short sales history. |
| R3 | Development delays | Coordination problems, academic workload, or lack of time among team members may delay sprint deliverables. |
| R4 | Misalignment with the Product Owner | Poorly defined requirements or frequent changes may generate rework and affect the stability of the backlog. |
| R5 | Technical issues (infrastructure or tools) | Errors in libraries (Prophet, FastAPI, Next.js), local environments, or deployment configuration may block development progress. |
| R6 | Model overfitting | The Prophet model may perform well on training data but fail when applied to new or unseen data, producing unreliable forecasts. |
| R7 | Dependency on a single team member | If a key person is unavailable, critical parts of the system — such as the Prophet pipeline or the inventory analysis logic — cannot be maintained or extended by the rest of the team. |

---

### 1.2.2 Probability and Impact Matrix

| Risk | Probability | Impact | Level |
|------|-------------|--------|-------|
| R1 | High | High | Critical |
| R2 | Medium | High | High |
| R3 | High | Medium | High |
| R4 | Medium | Medium | Medium |
| R5 | Medium | Medium | Medium |
| R6 | Medium | High | High |
| R7 | Low | High | Medium |

> Probability and impact are assessed on a three-point scale: High / Medium / Low. Level is determined by the combination of both dimensions.

---

### 1.2.3 RACI Matrix

| Activity | Scrum Master (Pablo) | Backend Dev (Martin) | UX Designer (Valentina) | Tester / QA (Juan Felipe) | Frontend Dev (Maria) | Product Owner |
|----------|----------------------|----------------------|--------------------------|---------------------------|----------------------|---------------|
| Risk identification | A | C | C | R | C | I |
| Risk analysis | A | C | C | R | C | C |
| Mitigation execution | A | R | R | R | R | I |
| Risk monitoring | A | C | C | R | C | I |

> R = Responsible · A = Accountable · C = Consulted · I = Informed

---

### 1.2.4 Mitigation Strategies

| Risk | Strategy | Responsible |
|------|----------|-------------|
| R1 – Insufficient or low-quality data | Implement input validation at upload time that rejects files with missing required columns, drops rows with null values in critical fields, and warns the user about data quality issues before processing begins. Provide reference CSV templates so clients upload data in the correct format. | Tester / QA (Juan Felipe) |
| R2 – Poor model selection | Evaluate multiple forecasting models (Prophet, ETS, ARIMA) using the same dataset and compare accuracy metrics (MAE, RMSE, MAPE). Select the model with the best aggregate performance and document the decision. A baseline comparison script (`compare_models.py`) is already present in the repository. | Backend Dev (Martin) |
| R3 – Development delays | Follow GitHub Flow strictly — short-lived branches, pull requests with peer review, and weekly sprint ceremonies. Use GitHub Projects to track backlog items and detect blockers early. | Scrum Master (Pablo) |
| R4 – Misalignment with the Product Owner | Hold weekly meetings with the Product Owner to review progress, validate acceptance criteria before implementation starts, and refine the backlog collaboratively. All user story criteria must be read before coding. | Scrum Master (Pablo) / Product Owner |
| R5 – Technical issues | Use isolated Python virtual environments (`venv`) for the backend and a pinned `package.json` for the frontend to ensure reproducible environments. Document setup steps in the README. Back up the PostgreSQL database regularly. | Backend Dev (Martin) |
| R6 – Model overfitting | Apply time-series cross-validation using Prophet's built-in `cross_validation` utility with a sliding window approach. Evaluate model performance on a held-out validation window and report MAPE per SKU so users can identify unreliable forecasts. | Backend Dev (Martin) |
| R7 – Dependency on a single team member | Document all critical modules — particularly the Prophet pipeline (`prophet_demand_forecast.py`) and inventory analysis (`inventory_analysis.py`) — with inline comments and architecture notes in the wiki. Conduct at least one knowledge-sharing session per sprint so more than one person can maintain each component. | Scrum Master (Pablo) |

---

# 2. Usability Testing Protocol

## Hypothesis #1: Historical data upload with effectiveness and efficiency

If the file ingestion process is clear and the status messages are understandable, users will be able to upload their sales and inventory files without errors (effectiveness) and in less than 3 minutes (efficiency), enabling the system to successfully start the prediction processing.

### Pre-questions

1. How do you currently manage your historical sales and inventory data (Excel, paper, system)?
2. If you had to upload that data to a web platform, what information would you expect to see after uploading it?

### Task #1

**Scenario:** You have just accessed Oceanic Predict for the first time. You have two files ready on your computer: one with historical sales (`reference_sales.csv`) and another with current inventory (`reference_inventory.csv`). You need to upload them so the platform can generate demand forecasts for your business.

**Instruction:** Upload both files on the platform using the corresponding section and verify that the system has received them correctly.

### Post-questions

1. Did you always understand what the platform was doing after uploading the files?
2. Was there any step that caused confusion or that you couldn’t easily find? Which one?

### Evaluation Criteria

- 4 out of 5 users upload both files correctly without needing help from the moderator.
- 4 out of 5 users complete the task in a time between 1:30 min and 3:00 min.
- At least 3 out of 5 users correctly identify the processing status indicator (queued, processing, ready).

---

## Hypothesis #2: Exploration of predictions with effectiveness and efficiency

If the Predictions view presents the model results in a visual and understandable way, users will be able to interpret the demand forecast of a specific SKU without errors (effectiveness) and in less than 2 minutes (efficiency), generating enough confidence in the results to make replenishment decisions.

### Pre-questions

1. How do you currently decide how much product to order or when to restock your inventory?
2. Have you used any tool before that makes predictions or projections? Did you trust its results?

### Task #2

**Scenario:** The system has already processed your data and has predictions available. Next week you must place an order with your supplier and need to know how many units of the product **FOODS_3_090** are expected to be sold in the next 30 days to avoid running out of stock or overstocking.

**Instruction:** Using the Predictions section, find the demand forecast for that product for the next month and tell the moderator what decision you would make based on what you see on the screen.

### Post-questions

1. Were the charts and numbers shown by the platform easy to understand? What was the most difficult to interpret?
2. Would you trust these results to make a real purchasing decision in your business? Why or why not?

### Evaluation Criteria

- 4 out of 5 users correctly identify the projected demand range (point value or interval) for the requested period.
- 4 out of 5 users complete the task in a time between 1:00 min and 2:00 min.
- At least 3 out of 5 users verbally express that they would trust the results to make a replenishment decision (without the moderator suggesting the answer).

## Hypothesis #3: Inventory Alert Identification with Efficacy and Efficiency

If the Inventory view clearly surfaces stockout alerts and critical SKU statuses, users will be able to identify products at risk of running out of stock without errors (efficacy) and in under 90 seconds (efficiency), allowing them to prioritize restocking decisions before a stockout occurs.

### Pre-task Questions

1. How do you currently find out when a product is about to run out of stock in your store?
2. What information would you expect a platform to show you when a product is at critical inventory levels?

### Task #3

**Scenario:** You are the operations manager and just received a complaint from one of your store locations that two products were out of stock last weekend, causing lost sales. You want to check which products in your inventory are currently at the highest risk of stocking out so you can act before it happens again.

**Instruction:** Using the platform, find all products currently flagged as critical stock risk and tell the moderator which one you would reorder first and why.

### Post-task Questions

1. Was it clear to you what "critical" meant in the context of this platform? Did the labels and colors help you understand the severity?
2. Was there any information you expected to see that was missing from the inventory view?

### Evaluation Criteria

- 4 out of 5 users locate the critical stockout alerts without navigating to the wrong section first.
- 4 out of 5 users complete the task in 30 s to 90 s.
- At least 3 out of 5 users can explain unprompted what action they would take based on the alert information shown.

---

## Hypothesis #4: Dashboard Overview Comprehension with Efficacy and Efficiency

If the main dashboard presents KPI cards, trend indicators, and alert summaries in a clear and consistent layout, users will be able to obtain a complete snapshot of their business performance without errors (efficacy) and in under 2 minutes (efficiency), reducing the need to navigate to multiple sections to understand the current state of their operation.

### Pre-task Questions

1. When you start your workday, what is the first thing you check to understand how your business is performing?
2. What three numbers or metrics would you consider essential to see on a single summary screen?

### Task #4

**Scenario:** You are starting your Monday morning and have 5 minutes before a meeting with your team. You want to quickly understand how the business performed last week: whether sales were up or down, if there are any inventory problems to address, and whether the demand forecasts are running correctly.

**Instruction:** Without navigating away from the main Dashboard, gather enough information to give your team a 3-sentence verbal summary of the current state of the business.

### Post-task Questions

1. Were you able to answer all three questions (sales performance, inventory health, forecast status) from the dashboard alone, or did you feel you needed to go elsewhere?
2. Was there any card, chart, or number on the dashboard whose meaning was unclear or confusing to you?

### Evaluation Criteria

- 4 out of 5 users produce a verbal summary that correctly reflects at least 2 of the 3 requested dimensions (sales, inventory, forecasts).
- 4 out of 5 users complete the task in 1:00 min to 2:00 min without leaving the dashboard page.
- At least 3 out of 5 users correctly interpret the delta indicators (e.g., +9.2% vs. prior period) without asking the moderator for clarification.

---

## Hypothesis #5: Platform Navigation and Feature Discovery with Efficacy and Efficiency

If the sidebar navigation uses clear labels and recognizable icons, users will be able to locate any major feature of the platform without errors (efficacy) and in under 30 seconds (efficiency), demonstrating that the information architecture matches users' mental models of a business analytics tool.

### Pre-task Questions

1. When you use a new software tool for the first time, what do you usually look at first to understand how it is organized?
2. What section names would you expect to find in a platform that helps you manage inventory and forecast sales demand?

### Task #5

**Scenario:** A colleague told you the platform has a section where you can see a bar chart of your best-selling products ranked by volume. You have never used this section before and need to find it on your own.

**Instruction:** Without asking the moderator for help, navigate to the section of the platform that shows historical sales data with a ranking of top-selling products, and tell the moderator when you have found it.

### Post-task Questions

1. Was the name and icon of the section you were looking for intuitive, or did you check other sections first before finding it?
2. Are there any section names in the sidebar that you find confusing or that you would rename to make them clearer?

### Evaluation Criteria

- 4 out of 5 users navigate directly to the correct section (Ventas Históricas) on their first or second attempt.
- 4 out of 5 users complete the task in under 30 seconds from the moment the instruction is given.
- At least 3 out of 5 users confirm that the sidebar label matched what they expected the section to be called.


---

## General evaluation scale (post-session)

At the end of both tasks, ask the participant to rate each statement from 1 to 5:

| # | Statement | 1 — Strongly disagree → 5 — Strongly agree |
|---|-----------|-------------------------------------------|
| 1 | I always knew where I was within the platform. | |
| 2 | The information presented was clear and understandable. | |
| 3 | I would use this platform regularly to manage my business. | |
| 4 | I consider the time to complete the tasks reasonable. | |
| 5 | I would feel comfortable using this platform without additional training. | |

**Final open question:**  
Is there anything you would change or add to the platform so that it better fits your way of working?

## Note
> This protocol defines only the **usability testing plan**.  
> Execution, data collection, and analysis will be conducted during **Sprint 3**.


---

# 3. Automatic Software Testing

## 3.1 Testing Strategy

Sprint 2 introduces automatic testing to complement the manual testing carried out in Sprint 1. The goal is to guarantee that the business logic delivered in each user story cannot silently break with future code changes. Each user story has at least two automated tests: a happy path that verifies the functionality works correctly, and an alternative or error path that verifies the system behaves correctly under invalid input or edge conditions.

The backend tests use **pytest** with a real PostgreSQL test database for integration tests (inventory analysis, endpoint tests) and FastAPI's `TestClient` for HTTP-layer tests. The Prophet training pipeline is excluded from the automated CI run and marked `@pytest.mark.slow` — it requires real training data and would exceed CI time limits. The frontend tests use **Jest** and **React Testing Library**, with all API calls mocked to keep tests self-contained.

| Functionality | Test Type | Justification |
|---------------|-----------|---------------|
| Function: `validate_sales_dataframe` (US-09) | Unit | `validate_sales_dataframe` is a pure function: it receives a DataFrame and returns a result without accessing the database or any external service. Unit tests are the most appropriate type — they verify that validation accepts correct inputs and rejects missing columns or invalid rows in an isolated, fast, and reproducible way. |
| Function: `validate_inventory_dataframe` (US-09) | Unit | For the same reasons as `validate_sales_dataframe`: a pure function with no external dependencies. Unit tests verify that it accepts a valid DataFrame and raises `ValueError` when required columns are missing. |
| Endpoint: `POST /upload-sales` (US-09) | Integration | US-09 requires that files can be uploaded and data persists. Integration tests exercise the full endpoint via `TestClient`: a valid CSV must return 200 with the correct saved row count, and a file with an unsupported extension must return 400 with a descriptive message. The Prophet pipeline is patched with a lambda to avoid blocking CI. |
| Endpoint: `POST /upload-inventory` (US-09) | Integration | US-09 also covers inventory data ingestion. Integration tests verify that a CSV with the required columns (`item_id`, `date`, `store_id`, `inventory_on_hand`, `lead_time_days`, `unit_cost`) returns 200 with the correct row count, and that a file with an unsupported extension returns 400 with a descriptive error message. |
| Algorithm: `run_inventory_analysis` — slow-moving detection and reorder point (US-08, US-10) | Integration | `run_inventory_analysis` is not a pure function: it reads from and writes to the `sales_transaction`, `inventory_snapshot`, and `inventory_analysis` tables. Integration tests are required to seed real data into the test database and run the full algorithm. Four tests cover both business outputs: two verify that `slow_moving_flag` and `immobilized_capital` are calculated correctly against the 90-day stock threshold (US-08), and two verify that `reorder_point` equals `avg_daily_forecast × lead_time_days` when forecast data exists, and is `null` when it does not (US-10). |
| Endpoint: `GET /api/inventory/alerts` (US-11) | Integration | The endpoint applies non-trivial business logic over combined inventory and forecast data: it classifies SKUs as critical/low based on `available_stock ≤ avg_daily_demand × lead_time_days`, calculates days until stockout, and sorts by urgency. The integration test exercises the full endpoint with data seeded in the database, verifying the response for both the no-inventory case and the case with a critical SKU. |
| Component: `AlertsTable` (US-11) | Component | The `AlertsTable` component consumes the alerts endpoint and renders either the empty state or the alert rows. The component test mocks `getInventoryAlerts` and verifies that the resulting DOM contains the empty state message or the 'Crítico' badge based on the mocked response. Testing the component in isolation allows verifying visual behavior independently of the database. |
| Component: `InventoryTable` — status badges (US-08, US-10) | Component | `InventoryTable` is a presentational component that receives props directly. Tests verify that it renders the 'Mov. Lento' badge when `slow_moving_flag=true` (US-08), the 'Reordenar' badge when `current_stock ≤ reorder_point` (US-10), and that the SKU search filter works correctly. Being props-driven, it requires no API mocks. |
| Endpoint: `GET /api/predictions/status` (US-12) | Integration | Pipeline status depends on records in `DataSource` and `Prediction`. The integration test verifies the case with no datasource (returns `status: no_data`) and the case with a datasource in `ready` state and an existing prediction (returns a non-null `last_run_at`). |
| Predictions page — pipeline states (US-12) | Component | The predictions page component renders different visual states based on the value returned by `getPredictionsStatus`: an orientative message when there is no data (`no_data`) and a processing notice while the pipeline runs (`processing`). Component tests mock the API call and verify that the correct text appears in the DOM, covering UI behavior independently of the backend. |
| Endpoint: `GET /api/predictions/metrics` (US-13) | Integration | The endpoint queries the `model_metrics` table. Integration tests verify the 404 response when there is no datasource, and the correct response structure (`aggregate` + `per_sku` with numeric values) when metrics exist in the database. |
| Component: `ReliabilityBanner` — model reliability banner (US-13) | Component | `ReliabilityBanner` is a presentational component that classifies model reliability as high, moderate, or low based on the percentage of SKUs with MAPE < 30%. Receiving props directly, it is tested in isolation: one test verifies it displays 'Alta fiabilidad' when all SKUs have MAPE < 30%, and another verifies it displays 'Fiabilidad baja' when most exceed that threshold. |

> **Note — upsert behavior (US-09):** The upsert mechanism (`INSERT ... ON CONFLICT DO UPDATE`) that accumulates data across successive uploads does not have a dedicated automated test. The reason is that it is a database engine guarantee (PostgreSQL), not application logic: the correct SQL is already exercised implicitly every time `test_upload_sales_valid_csv_stores_rows` and `test_upload_inventory_valid_csv_stores_rows` run the endpoint without error. Writing a test that uploads the same CSV twice and counts rows in the table would validate PostgreSQL's behavior, not the application code, and is out of scope for this sprint's integration tests.

## 3.2 Implemented Tests

The following 30 automated tests were implemented and passed successfully in both the local environment and CI. CI results are documented in section 3.3.

| ID | File | Test | Functionality (US) | Type | Result |
|----|------|------|--------------------|------|--------|
| BE-01 | `test_validation.py` | `test_sales_valid_dataframe_passes` | `validate_sales_dataframe` (US-09) | Unit | ✅ |
| BE-02 | `test_validation.py` | `test_sales_missing_required_column_raises` | `validate_sales_dataframe` (US-09) | Unit | ✅ |
| BE-03 | `test_validation.py` | `test_sales_invalid_rows_are_dropped` | `validate_sales_dataframe` (US-09) | Unit | ✅ |
| BE-04 | `test_validation.py` | `test_inventory_valid_dataframe_passes` | `validate_inventory_dataframe` (US-09) | Unit | ✅ |
| BE-05 | `test_validation.py` | `test_inventory_missing_required_column_raises` | `validate_inventory_dataframe` (US-09) | Unit | ✅ |
| BE-06 | `test_inventory_analysis.py` | `test_slow_moving_flag_true_when_high_doh` | `run_inventory_analysis` — slow-moving (US-08) | Integration | ✅ |
| BE-07 | `test_inventory_analysis.py` | `test_slow_moving_flag_false_when_fast_rotation` | `run_inventory_analysis` — slow-moving (US-08) | Integration | ✅ |
| BE-08 | `test_inventory_analysis.py` | `test_reorder_point_calculated_from_forecast` | `run_inventory_analysis` — reorder point (US-10) | Integration | ✅ |
| BE-09 | `test_inventory_analysis.py` | `test_reorder_point_none_when_no_forecast` | `run_inventory_analysis` — reorder point (US-10) | Integration | ✅ |
| BE-10 | `test_api_endpoints.py` | `test_upload_sales_valid_csv_stores_rows` | `POST /upload-sales` (US-09) | Integration | ✅ |
| BE-11 | `test_api_endpoints.py` | `test_upload_sales_unsupported_format_returns_400` | `POST /upload-sales` (US-09) | Integration | ✅ |
| BE-12 | `test_api_endpoints.py` | `test_upload_inventory_valid_csv_stores_rows` | `POST /upload-inventory` (US-09) | Integration | ✅ |
| BE-13 | `test_api_endpoints.py` | `test_upload_inventory_unsupported_format_returns_400` | `POST /upload-inventory` (US-09) | Integration | ✅ |
| BE-14 | `test_api_endpoints.py` | `test_get_alerts_no_inventory_returns_empty` | `GET /api/inventory/alerts` (US-11) | Integration | ✅ |
| BE-15 | `test_api_endpoints.py` | `test_get_alerts_critical_sku_appears_first` | `GET /api/inventory/alerts` (US-11) | Integration | ✅ |
| BE-16 | `test_api_endpoints.py` | `test_get_status_no_datasource_returns_no_data` | `GET /api/predictions/status` (US-12) | Integration | ✅ |
| BE-17 | `test_api_endpoints.py` | `test_get_status_ready_returns_timestamp` | `GET /api/predictions/status` (US-12) | Integration | ✅ |
| BE-18 | `test_api_endpoints.py` | `test_get_metrics_no_datasource_returns_404` | `GET /api/predictions/metrics` (US-13) | Integration | ✅ |
| BE-19 | `test_api_endpoints.py` | `test_get_metrics_returns_aggregate_and_per_sku` | `GET /api/predictions/metrics` (US-13) | Integration | ✅ |
| FE-01 | `InventoryTable.test.tsx` | renders 'Mov. Lento' badge for item with `slow_moving_flag=true` | `InventoryTable` (US-08) | Component | ✅ |
| FE-02 | `InventoryTable.test.tsx` | does not render 'Mov. Lento' badge for item with normal rotation | `InventoryTable` (US-08) | Component | ✅ |
| FE-03 | `InventoryTable.test.tsx` | renders 'Reordenar' badge when `current_stock` is below `reorder_point` | `InventoryTable` (US-10) | Component | ✅ |
| FE-04 | `InventoryTable.test.tsx` | filters items by `item_id` when search input changes | `InventoryTable` (US-10) | Component | ✅ |
| FE-05 | `InventoryTable.test.tsx` | shows 'No se encontraron SKUs' when search matches nothing | `InventoryTable` (US-10) | Component | ✅ |
| FE-06 | `AlertsTable.test.tsx` | shows empty state message when API returns no alerts | `AlertsTable` (US-11) | Component | ✅ |
| FE-07 | `AlertsTable.test.tsx` | renders critical alert row with 'Crítico' badge and `item_id` | `AlertsTable` (US-11) | Component | ✅ |
| FE-08 | `PredictionsPage.test.tsx` | shows the no-data message when no predictions exist | Predictions page (US-12) | Component | ✅ |
| FE-09 | `PredictionsPage.test.tsx` | shows the processing message while the pipeline is running | Predictions page (US-12) | Component | ✅ |
| FE-10 | `PredictionsPage.test.tsx` | shows 'Alta fiabilidad' when 80%+ of SKUs have MAPE < 30 | `ReliabilityBanner` (US-13) | Component | ✅ |
| FE-11 | `PredictionsPage.test.tsx` | shows 'Fiabilidad baja' when fewer than 60% of SKUs have MAPE < 30 | `ReliabilityBanner` (US-13) | Component | ✅ |

## 3.3 Test Execution

All 30 automated tests passed in GitHub Actions CI. The backend job runs pytest against a live PostgreSQL service container; the frontend job runs Jest in jsdom.

Line coverage measures the percentage of lines of code that were actually executed during the test run. A line that is never reached by any test is counted as uncovered. Higher coverage means more of the code's behavior has been verified automatically.

### Backend — 19/19 passed

| Module | Line coverage |
|--------|--------------|
| `api/validation.py` | 85% |
| `inventory/inventory_analysis.py` | 97% |
| `api/main.py` | 58% |
| **Total** | **69%** |

`inventory_analysis.py` and `validation.py` reach high coverage because the tests exercise their core business logic directly. `api/main.py` scores lower because it also contains the Prophet training pipeline and several auxiliary endpoints (sales filters, date range, etc.) that are outside the scope of Sprint 2's automated tests — those lines exist in the file but no test triggers them.

### Frontend — 11/11 passed (3 suites)

| File | Line coverage |
|------|--------------|
| `components/alerts-table.tsx` | 94% |
| `components/tables/InventoryTable.tsx` | 78% |
| `app/predictions/page.tsx` | 51% |

`alerts-table.tsx` and `InventoryTable.tsx` score well because they are presentational components: the tests render them directly with controlled props and cover most of their visible paths. `predictions/page.tsx` scores lower because the file also contains the interactive forecast chart and the metrics modal — both are mocked in the tests (recharts is replaced with a stub, the modal is not opened) so those lines are never executed. The business logic that matters for Sprint 2 — the pipeline state display and the reliability classification — is fully covered through the dedicated `ReliabilityBanner` component tests.

### CI Results (PR merge to main)

![CI Results 1](https://github.com/user-attachments/assets/cd89ed34-bb88-400a-97d7-7eccb0db2fdc)

![CI Results 2](https://github.com/user-attachments/assets/f4561070-51a4-4d8e-8a83-556f8a38dfa8)

![CI Results 3](https://github.com/user-attachments/assets/59e616da-962a-4375-84fa-8666cbb7111b)

# 4. Sprint 2 Development

## 4.1 Sprint Goal

Building on the end-to-end MVP delivered in Sprint 1, Sprint 2 focused on transforming the platform from a basic data pipeline into a decision-support system that any business user, not just a data analyst, can act on.

This sprint targeted four key areas: 
1. Upgrading the **inventory module** from hardcoded logic into a fully dynamic analytical engine 
2. Adding model **accuracy metrics** so users can assess how reliable the forecasts are before acting on them. 
3. Improving the **data update flow** so that re-uploading files refreshes records intelligently instead of overwriting history.
4. Build a layer of **contextual guidance** like alerts, status badges, hover-based explanations, and step-by-step reasoning panels, so that a business owner, inventory manager, data analyst, or account manager can look at the dashboard and know exactly what to do next, without needing to interpret raw numbers on their own.

The sprint goal was to make the system genuinely useful in production, not just displaying data, but guiding the user toward the right decision at the right time.

...

## 4.2 Functional Compliance Report

### Introduction

This section summarizes the planned functionalities for **Sprint 2**, evaluates the implementation status of each user story against its acceptance criteria, and documents key technical decisions made during development. Sprint 2 built upon the data foundation established in Sprint 1, extending the platform with advanced inventory intelligence, model reliability metrics, and a guided user experience layer designed to support decision-making across different business roles.

---

## Sprint 02 User Stories Overview

|  |  |
|:-----:|:------:|
|  | <img width="1000" alt="image" src="https://github.com/user-attachments/assets/2b0bd050-5029-4b84-938d-daee8696e6fe" />|

> *Overview table of all User Stories planned for Sprint 02, including their IDs, descriptions, and status.*

---

## US-08 — Slow-Moving Inventory Detection

> **As an inventory manager, I want the system to identify slow-moving products with immobilized capital so that I can take action to reduce excess stock.**

### Acceptance Criteria

- [x] The system calculates and displays the Days of Holding (DOH) per SKU  
- [x] Products below a defined turnover threshold are flagged as slow-moving  
- [x] The inventory dashboard shows the total capital value tied up in slow-moving inventory  

### Implementation Status: ✅ Implemented

### Explanation

The slow-moving inventory detection feature is fully implemented within the `inventory_analysis.py` engine. This process runs automatically after every inventory upload and after each Prophet forecasting model retraining.

The system calculates **Days of Holding (DOH)** for each SKU based on its historical sales velocity rather than using a fixed generic period. This ensures fair and accurate results for both newly launched and mature products.

```python
sku_effective_days = min(days_since_first_sale_for_sku, 365)
avg_daily_sales = total_units_sold / sku_effective_days
days_of_stock = inventory_on_hand / avg_daily_sales (DOH)
```

Using the SKU’s own historical activity window prevents recently introduced products from being penalized with artificially low demand averages.

### Classification Logic

After calculating DOH, each SKU is automatically classified into one of three inventory health categories:

| DOH Range | Classification | Status |
|-----------|---------------|--------|
| ≤ 90 days | Normal rotation | OK (Green) |
| 91 – 180 days | Slow-moving | Mov. Lento (Yellow) |
| > 180 days | Dead stock | Stock Muerto (Red) |

These thresholds reflect commonly used inventory management points. For the MVP scope, they are applied universally across products, although the architecture supports future category-specific customization.

### Immobilized Capital Calculation

For every SKU classified as **Slow-moving** or **Dead stock**, the system also calculates the capital trapped in inventory:

```python
immobilized_capital = inventory_on_hand * unit_cost
```
 
### Frontend Visibility

The Inventory dashboard displays this analysis through:

- **Capital Inmovilizado** stat card showing total value tied up in flagged products  
- **Movimiento Lento** stat card showing number of affected SKUs  
- Color-coded status badges in the inventory table  
- Quick filter tabs:
  - Movimiento Lento  
  - Stock Muerto  

### Evidence

| Order | Description | Result |
|------:|------------|--------|
| 1 | Inventory table showing a SKU flagged as slow-moving with its DOH value and yellow status badge. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/844076ca-9790-453d-a0b2-f277dae5e0c0" /> |
| 2 | Stat cards highlighting total immobilized capital and slow-moving SKU count on the inventory page. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/650f2bce-2761-454c-883f-f09281eae221" /> |

---
## US-09 — Update Historical Data

> **As a data analyst, I want to update previously uploaded historical data so that the prediction models reflect the most recent information.**

### Acceptance Criteria

- [x] The system allows uploading a new file that replaces or appends to existing historical data
- [x] Updates are persisted correctly in the database

### Implementation Status: ✅ Implemented

### Explanation

Data updates are handled through an **upsert strategy** on both the sales and inventory upload endpoints. When a new file is uploaded, the system inserts new records and updates existing ones, it never creates duplicates or silently overwrites unrelated data.

```python
# Unique conflict key for sales
ON CONFLICT (company_id, item_id, COALESCE(store_id, ''), date)
DO UPDATE SET units_sold = EXCLUDED.units_sold, sell_price = EXCLUDED.sell_price, ...
```
This means uploading a second file with overlapping dates will update those records, while new dates are simply appended, preserving the full historical accumulation that Prophet needs for accurate forecasting. Unsupported file formats (.txt, .pdf, etc.) are rejected with a clear error message before any processing begins.

### Evidence

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | PostgreSQL row count after uploading the first sales CSV — initial records persisted correctly. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/3ba87ba8-4445-45fc-8a86-391e70ac2bd1" /> |
| 2 | PostgreSQL row count after uploading a second sales CSV with additional dates — rows accumulated via upsert with no duplicates. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/d621d985-b8eb-4616-be7f-e77cded80a47" /> |
| 3 | Frontend confirmation view showing both uploads processed successfully, with their respective row counts displayed. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/a4049a26-0600-4cf0-98a1-dd51fda497fe" /> |

--- 

## US-10 — Reorder Point Calculation

> **As an inventory manager, I want the system to calculate the reorder point per SKU so that I know exactly at what stock level I should place a new order.**

### Acceptance Criteria

- [x] The system calculates the reorder point per SKU based on lead time and projected demand from the forecast
- [x] The reorder point is displayed in the inventory table alongside existing stock fields
- [x] SKUs where current inventory is at or below the reorder point are visually flagged

### Implementation Status: ✅ Implemented

### Explanation

The reorder point is calculated per SKU using the **Prophet forecast** as the demand source, not historical averages, so the threshold adapts to the projected sales trend rather than past behavior.

```python
avg_daily_forecast = AVG(predicted_demand) over next 30 days from MIN(forecast_date)
reorder_point      = avg_daily_forecast × lead_time_days
safety_stock       = avg_daily_forecast × (lead_time_days × 0.25)
```
The logic answers one question: "If I place an order today, do I have enough stock to last until it arrives?" The reorder point marks exactly the stock level at which the answer becomes no. A 25% safety stock buffer is also computed to account for demand variability during the lead time window.

When a SKU's current stock falls at or below its reorder point, it is immediately flagged with a Reordenar badge (red) in the inventory table, flagged as the highest priority status in the system. The reorder point value is also displayed as a dedicated column alongside current stock, available stock, and lead time, so the manager can see at a glance how close each SKU is to the threshold.

If no forecast exists for a SKU (Prophet has not run yet), the reorder point is stored as null and the column displays, without breaking the view.

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Inventory table displaying the reorder point column alongside stock fields. |<img width="1200" alt="image" src="https://github.com/user-attachments/assets/0cf32624-4455-4b6e-8475-1de69c67d76f" /> |
| 2 | SKU flagged with Reordenar badge when current stock is at or below the reorder point. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/5c59c627-e32a-41ff-9b05-6610f3b3bb9d" />|

--- 

## US-11 - Stockout Alerts & Risk Identification

> **As an inventory manager, I want the system to identify SKUs at risk of stockout and alert me when inventory levels are critically low so that I can prioritize reorder decisions before stock runs out.**

### Acceptance Criteria

- [x] The system identifies SKUs where projected demand exceeds available inventory within the lead time window
- [x] At-risk SKUs are flagged with estimated days until stockout
- [x] The dashboard displays a prioritized list of at-risk SKUs and their alerts ordered by urgency

### Implementation Status: ✅ Implemented

### Explanation

Stockout risk is evaluated per SKU by comparing available stock against the projected demand during the supplier lead time window. The system operates in two modes depending on data availability.

```python
demand_during_lead_time = avg_daily_demand × lead_time_days
```
### Classification
```
if available_stock <= demand_during_lead_time:           → "critical"
elif available_stock <= demand_during_lead_time × 1.25:  → "low"
```
When Prophet forecasts are available, avg_daily_demand is sourced from the model predictions, making the alert forward-looking. If no forecast exists yet, the system automatically falls back to historical sales averages so alerts are still generated without requiring a completed training run.

For each at-risk SKU, the system also computes the suggested order quantity to cover the lead time with a 25% safety margin:

```python
units_to_order = max(ceil(demand_during_lead_time × 1.25 − available_stock), reorder_quantity)
```

Alerts are surfaced in two places:

Global notification toast: appears automatically on every page when at-risk SKUs are detected, with a numeric badge on the notification bell showing the total alert count

Dashboard alerts table: displays a prioritized list ordered by urgency (Critical first, then Low), showing each SKU's status, days until stockout, stock vs projected demand, and suggested order quantity

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Global notification toast showing stockout alert on page load. |<img width="1200" alt="image" src="https://github.com/user-attachments/assets/551c5407-7b25-4a34-8110-3820807e7e36" /> |
| 2 | Dashboard alerts table with SKUs ordered by urgency, including days until stockout and suggested order quantity. |<img width="1200" alt="image" src="https://github.com/user-attachments/assets/d280f46e-4a0e-4683-ba5f-85461a747b44" />|
| 3 | Inventory table showing "Atención" badge on every at-risk SKU| <img width="1200" alt="image" src="https://github.com/user-attachments/assets/720cd257-27c1-4eba-94ed-00804e1dcc3a" />|

## US-12 - Automatic Prediction Refresh

> **As a data analyst, I want predictions to refresh automatically when new data is available so that the dashboard always reflects the latest forecasts.**

### Acceptance Criteria

- [x] The system detects when new data has been loaded and triggers a prediction refresh automatically
- [x] The dashboard reflects updated predictions without requiring manual intervention
- [x] The timestamp of the last prediction run is visible to the user

### Implementation Status: ✅ Implemented

### Explanation

Every time a new sales file is uploaded, the system automatically triggers the Prophet training pipeline in the background, no manual action required. The pipeline transitions the data source status from `uploaded` → `processing` → `ready`, and the frontend polls this status every 10 seconds, updating the UI in real time without a page reload. Once training completes, all forecast views refresh automatically and the timestamp of the last prediction run becomes visible in the top right of the Predictions page.

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Predictions page showing forecast and last run timestamp after uploading the first sales file. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/e6cf9718-2229-4cbb-9d79-cd48499b5b93" /> |
| 2 | Predictions page after uploading a second sales file — timestamp updated and forecast refreshed automatically. |<img width="1200" alt="image" src="https://github.com/user-attachments/assets/987594ab-dd39-48e0-808b-d237354e005c" />|

## US-13 - Model Accuracy Metrics

> **As a data analyst, I want to see prediction accuracy metrics so that I can assess the reliability of the forecasting models.**

### Acceptance Criteria

- [x] The system displays MAE, RMSE, and MAPE for each SKU's prediction model
- [x] Actual vs. predicted values are visualized with variance percentages
- [x] The system displays the accuracy metrics corresponding to the last prediction run

### Implementation Status: ✅ Implemented

### Explanation

After each Prophet training run, the system automatically computes five accuracy metrics per SKU using the last ~20% of historical data as a validation window, and persists them in the `model_metrics` table. These are exposed through `GET /api/predictions/metrics` and displayed in the **"Ver métricas del modelo"** modal on the Predictions page.

The button includes a reliability banner summarizing how many SKUs meet the quality threshold, five aggregate metric cards (MAE, RMSE, MAPE, Confidence Interval Coverage, and Bias) with color-coded quality tiers and contextual hover guides, and a per-SKU table sorted from best to worst MAPE so analysts can immediately identify which products have the least reliable forecasts.

MAPE thresholds are labeled as Excellent / Good / Moderate / High Uncertainty rather than tied to a specific sector, making the system applicable beyond retail.

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Predictions page showing the "Ver métricas del modelo" button. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/3e73bd00-4233-4e11-8d2c-214b17c408c5" /> |
| 2 | Metrics mbutton open — reliability banner, aggregate cards with color coding, and per-SKU table. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/ef71c231-6b01-4593-bbed-d7f58f9551c5" /> |

## BUG - No error message displayed when uploading unsupported file format


| Field | Detail |
|---|---|
| **ID** | Bug #28 |
| **Title** | Unsupported file format uploaded — no feedback shown to user |
| **Reported In** | Sprint 1 |
| **Status** | ✅ Resolved |


### Description

When uploading a file with an unsupported format (`.docx`, `.pdf`, etc.) on the Data Ingestion page, the backend correctly rejected the file, but the frontend did not display any error message to the user. The interface remained silent, giving no indication of what went wrong.

### Root Cause

The upload component did not render the `message` field from the error response when the status code was different from 200. The validation message existed in the backend but never reached the UI.

### Implemented Fix

The frontend now captures the backend error message and displays it in red below the file selector, with the text:

> *"Format not supported: .docx. Use .csv, .xlsx or .xls"*

The error becomes visible immediately without requiring a page refresh.

### Evidence

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Red message showing invalid format and supported file types  | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/1c8ddeed-f196-4def-ad9e-03b73ac560a4" />


## Bug #30 — Missing Columns Error: Message Not Rendered Correctly

| Field | Detail |
|---|---|
| **ID** | Bug #30 |
| **Related TC** | TC-05 |
| **Related US** | US-02 — Data Validation |
| **Status** | ✅ Resolved |

### Description

When uploading a file with missing required columns, the system correctly rejected the file, but the error message was not rendered in a readable or user-friendly format.

### Fix
The error message is now properly rendered, clearly listing the missing columns.

### Evidence

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Missing columns displayed clearly | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/7eea35c3-0c51-418a-a0d8-b8694689d4fa" />|

---

## 4.3 Technical Management

### Git & Version Control

The team continued using GitHub for source code versioning and parallel development throughout Sprint 2, applying the standardized branching convention planned at the end of Sprint 1.

The workflow followed these practices:

- **Feature branching** was enforced for every User Story, bug fix, and technical task. No direct commits to `main` were made.
- A consistent **naming convention** was applied across all branches: `feat/` for new functionality, `fix/` for bug corrections, and `chore/` for technical or CI tasks.
- All changes were integrated into `main` exclusively through **Pull Requests**, enabling peer review before merging.
- Commits were written with clear, descriptive messages following a `type(scope): description` format to document development progress.

### Pull Requests — Sprint 2

| PR | Branch | Description |
|---|---|---|
| #35 | `feature/update-historical-data` | US-09 — Upsert on upload endpoints |
| #36 | `feature/auto-prediction-refresh` | US-12 — Prophet pipeline as background task |
| #38 | `feature/reorder-point-calculation` | US-10 — Reorder point calculation |
| #39 | `feat/slow-moving-inventory` | US-08 — Slow-moving detection and immobilized capital |
| #41 | `fix/upload-error-messages` | Bug #28 & #30 — Upload error message rendering |
| #42 | `feature/stockout-alerts` | US-11 — Stockout alerts and risk identification |
| #44 | `fix/inventory-analysis-regression` | Fix DOH regression, dead stock tier, date anchoring |
| #47 | `feat/inventory-ux` | Alerts redesign, global notifications, badges |
| #49 | `feat/inventory-analysis-panel` | Expandable per-SKU analysis panel |
| #50 | `feat/model-accuracy-metrics` | US-13 — MAE, RMSE, MAPE metrics modal |
| #51 | `chore/automatic-tests` | CI pipeline — pytest (backend) and Jest (frontend) |
| #52 | `fix/ets-comparison-prophet-tuning` | Fix bias in Prophet evaluation and ETS comparison plots |

### CI/CD Pipeline

A continuous integration pipeline (GitHub Actions) was introduced in Sprint 2 (PR #51). It runs automatically on every Pull Request before merging to `main` and executes:

- **Backend:** `pytest` — unit and integration tests covering validation, inventory analysis, and API endpoints.
- **Frontend:** `Jest` — component tests for the inventory, alerts, and predictions pages.

### Sprint 2 Code Completeness

All source code corresponding to the Sprint 2 deliverables is consolidated in the `main` branch of the repository. This includes:

- The backend API with all Sprint 2 endpoints (inventory analysis, stockout alerts, model metrics, upsert support)
- The frontend application (inventory page with expandable analysis panel, global alert notifications, predictions page with accuracy metrics modal)
- Database schema updates (ModelMetrics table, functional unique indexes for upsert)
- The Prophet ML pipeline with background execution, in-sample validation metrics, and automatic inventory analysis refresh

The repository reflects the complete, deployable state of the Sprint 2 deliverable.
...

# 5. Project Management

## 5.1 Repository and Backlog

Here are the links for the repository's source code and the project backlog:
* [Github Repository](https://github.com/Bosnape/Oceanic-Demand-Forecast)
* [Updated Backlog - Sprint 2 closed](https://github.com/users/Bosnape/projects/4/views/1)

## 5.2 Weekly Meetings

The weekly meetings with the Product Owner for this Sprint are listed [here](https://github.com/Bosnape/Oceanic-Demand-Forecast/wiki/Weekly-meetings).