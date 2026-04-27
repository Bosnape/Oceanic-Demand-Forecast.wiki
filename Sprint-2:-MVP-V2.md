# 1. Business Case

## 1.1 Finances

### 1.1.1 Pre-Operation Budget

...

### 1.1.2 Operation Budget

#### Fixed Costs

...

#### Variable Costs

...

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

# 2.1 Tasks

### T1. User Authentication (US-16)
- "As a user, I want to register and log into the platform with secure credentials so that my data and access are protected."
- Expected flow: Login → Access dashboard

---

### T2. Oceanic ERP Integration (US-14)
- "As a data analyst, I want the platform to synchronize automatically with Oceanic ERP so that sales and inventory data stays current without manual uploads."
- Expected flow: Connect to ERP → Validate upload

---

### T3.  Sales View (US-15)
- "As a business owner, I want to explore historical sales data in a dedicated view so that I can analyze past performance by product, store, and time period."
- Expected flow: Open dashboard → Select metrics → Interpret visualizations

---

### T4. Demand Prediction Alerts (US-17)
- "As a business owner, I want to receive automated alerts when predicted demand deviates significantly from expected levels so that I can respond proactively."
- Expected flow: Recibe notification → Select product/SKU → View forecast

---

### T5. Future Inventory Projection (US-18)
- "As an inventory manager, I want the system to recommend future inventory levels based on demand forecasts so that I can plan replenishment more accurately."
- Expected flow: View projections → Identify shortages or overstock

---

### T6. Export report (US-19)
- "As a data analyst, I want to export dashboard results in PDF or Excel format so that I can share findings and support planning meetings outside the platform."
- Expected flow: Select report → Export file

---

### T7. Audit logs (US-20)
- "As a data analyst, I want to review logs of data loads and model execution history so that I can monitor system activity and diagnose issues."
- Expected flow: Access logs → Filter/search events

---

# 2.2 Hypotheses and Research Questions

## General Hypotheses
- H1: Users can complete key tasks without assistance on their first attempt.
- H2: Data visualizations improve user understanding and decision-making.
- H3: Predictions are understandable for non-technical users.
- H4: Data upload does not create significant friction.

---

## Hypotheses and Questions by User Story

### US-16: Authentication
- Hypothesis: The login flow is clear and efficient.
- Research Questions:
  - Can users log in without guidance?
  - Do users encounter errors during login?

---

### US-14: Data Upload
- Hypothesis: Users can connet their ERP without assistance.
- Research Questions:
  - Is the ERP able to connet?
  - Are upload errors understandable?

---

### US-15: Visualization
- Hypothesis: Dashboards are intuitive and easy to interpret.
- Research Questions:
  - Do users understand the charts?
  - Can they identify trends easily?

---

### US-17: Demand Prediction
- Hypothesis: Users understand and trust the forecast results.
- Research Questions:
  - Do users understand what the prediction represents?
  - Do they trust the output?

---

### US-18: Inventory Projection
- Hypothesis: Inventory projections support planning decisions.
- Research Questions:
  - Can users identify shortages or overstock?
  - Can they make decisions based on this information?

---

### US-19: Report Export
- Hypothesis: Exporting reports is straightforward.
- Research Questions:
  - Can users easily find the export option?
  - Is the exported format useful?

---

### US-20: Audit Logs
- Hypothesis: Logs are understandable and usable.
- Research Questions:
  - Do users understand the information displayed?
  - Can they trace system activity?

---

# 2.3 Evaluation Criteria

## 1. Success Rate
- Percentage of users who complete the task without assistance
- Target: ≥ 85%

---

## 2. Task Completion Time
- Average time to complete each task
- Targets:
  - Login: < 30 seconds  
  - Data upload: < 1 minutes  
  - View prediction: < 3 minute  

---

## 3. Error Rate
- Number of errors per task
- Types:
  - Critical error (blocks task completion)
  - Minor error (causes confusion)
- Target:
  - ≤ 1 critical error per task

---

## 4. Efficiency
- Steps taken vs expected steps
- Target: ≤ 20% deviation

---

## 5. User Satisfaction
- Measured using Likert scale (1–5)
- Evaluation dimensions:
  - Ease of use
  - Clarity of information
  - Trust in the system
- Target: ≥ 4/5

---

## 6. Results Comprehension
- Percentage of users who correctly interpret:
  - Predictions
  - Visualizations
- Target: ≥ 90%

---

## 7. Qualitative Observations
- Common doubts
- Friction points
- User comments and feedback

---

## Note
This protocol defines only the **usability testing plan**.  
Execution, data collection, and analysis will be conducted during **Sprint 3**.

...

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

...

## 4.2 Functional Compliance Report

...

## 4.3 Technical Management

...

# 5. Project Management

## 5.1 Repository and Backlog

Here are the links for the repository's source code and the project backlog:
* [Github Repository](https://github.com/Bosnape/Oceanic-Demand-Forecast)
* [Updated Backlog - Sprint 2 closed](https://github.com/users/Bosnape/projects/4/views/1)

## 5.2 Weekly Meetings

The weekly meetings with the Product Owner for this Sprint are listed [here](https://github.com/Bosnape/Oceanic-Demand-Forecast/wiki/Weekly-meetings).