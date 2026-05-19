# 1. Business Case

## 1.1 Project Viability
...

## 1.2 Conclusions
...

# 2. Usability Testing Results

## 2.1 Execution Summary
...

## 2.2 Results per Hypothesis
...

## 2.3 Conclusions and UI Adjustments
...

# 3. User Manual

The platform user manual is maintained as a standalone document. See [User Manual](User-Manual).

| Section | Description |
|---------|-------------|
| Getting Started | Login and navigation |
| Uploading Your Data | Sales and inventory file upload |
| Dashboard | KPIs, stockout alerts, demand alerts |
| Demand Forecast | 90-day predictions per SKU |
| Historical Sales | Filters, charts, and export |
| Inventory | Reorder alerts and stock projections |
| Audit Logs | Upload and model execution history |

# 4. App Deployment

## 4.1 Deployment Process

### Infrastructure Setup

**Cloud Provider:** AWS (Amazon Web Services)
**Environment:** AWS Learner Lab
**Instance Type:** EC2 t2.medium
**Region:** us-east-1
**Operating System:** Ubuntu 20.04 LTS

### Instance Details
- **Instance ID:** i-04481bedc8909904f
- **Public IPv4:** 52.205.157.189
- **Private IPv4:** 172.31.46.49
- **Status:** Running
- **Process Manager:** PM2 (Node Process Manager)

### Application Architecture

The application is deployed as a full-stack web application with the following components:

#### Backend (FastAPI)
- **Port:** 8000
- **Framework:** FastAPI with Uvicorn
- **Language:** Python 3.9+

#### Frontend (Next.js)
- **Port:** 3000
- **Framework:** Next.js 16.1.6 with React
- **Language:** TypeScript/JavaScript

### Deployment Steps

#### 1. Clone Repository
```bash
git clone <repository-url>
cd Oceanic-Demand-Forecast
```

#### 2. Backend Setup
```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

#### 3. Frontend Setup
```bash
cd frontend/src
npm install
npm run build
```

#### 4. Configure CORS (Critical Step)
**File:** `backend/api/main.py`

Add CORS middleware configuration to allow requests from the frontend:
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",
        "http://172.31.46.49:3000",
        "http://52.205.157.189:3000",
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

#### 5. Configure API Base URL
**File:** `frontend/src/lib/api.ts`

Update the API endpoint to use the public IP:
```typescript
const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL || 'http://52.205.157.189:8000'
```

#### 6. Start Services with PM2
```bash
# Start backend
pm2 start "python main.py" --name backend --cwd ~/Oceanic-Demand-Forecast/backend/api

# Start frontend
pm2 start "npm start" --name frontend --cwd ~/Oceanic-Demand-Forecast/frontend/src

# Save PM2 configuration
pm2 save
pm2 startup
```

#### 7. Verify Deployment
```bash
# Check status
pm2 status

# View logs
pm2 logs backend
pm2 logs frontend
```

### Post-Deployment Configuration

#### Environment Variables (If Required)
Create `.env` file in backend directory:
```
DATABASE_URL=<your-database-url>
API_HOST=0.0.0.0
API_PORT=8000
```

Create `.env.local` file in frontend/src directory:
```
NEXT_PUBLIC_API_URL=http://52.205.157.189:8000
```

#### Security Group Configuration
Ensure AWS Security Group allows:
- **Inbound Port 3000** (Frontend) - HTTP from 0.0.0.0/0
- **Inbound Port 8000** (Backend) - HTTP from 0.0.0.0/0
- **Inbound Port 22** (SSH) - For management access

---

## 4.2 Deployment Evidence

### Application Access
- **Frontend URL:** http://52.205.157.189:3000/dashboard
- **Backend API:** http://52.205.157.189:8000

### PM2 Process Status

#### Process Table
```
┌────┬─────────────┬─────────────┬─────────┬─────────┬──────────┬────────┬──────┬───────────┬──────────┬──────────┬──────────┬──────────┐
│ id │ name        │ namespace   │ version │ mode    │ pid      │ uptime │ ↺    │ status    │ cpu      │ mem      │ user     │ watching │
├────┼─────────────┼─────────────┼─────────┼─────────┼──────────┼────────┼──────┼───────────┼──────────┼──────────┼──────────┼──────────┤
│ 0  │ backend     │ default     │ N/A     │ fork    │ 18378    │ 13m    │ 3    │ online    │ 0%       │ 233.6mb  │ ubuntu   │ disabled │
│ 3  │ frontend    │ default     │ N/A     │ fork    │ 18888    │ 0s     │ 1    │ online    │ 0%       │ 22.1mb   │ ubuntu   │ disabled │
└────┴─────────────┴─────────────┴─────────┴──────────┴──────────┴────────┴──────┴───────────┴──────────┼──────────┼──────────┼──────────┘
```

### Backend Service Logs

#### Startup Logs
```
INFO:     Started server process [18378]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

#### Database Initialization
```
Tables detected in the database:
  - company
  - data_source
  - sales_transaction
  - prediction
  - inventory_snapshot
  - inventory_analysis
  - model_metrics
```

#### Successful API Requests
```
INFO:     190.158.28.67:33395 - "GET /predictions/status HTTP/1.1" 200 OK
INFO:     190.158.28.67:33395 - "GET /predictions HTTP/1.1" 200 OK
INFO:     190.158.28.67:33395 - "GET /sales HTTP/1.1" 200 OK
```

### Frontend Service Logs

#### Build Output
```
▲ Next.js 16.1.6 (Turbopack)

✓ Compiled successfully in 14.7s
✓ Collecting page data using 1 worker in 553.6ms
✓ Generating static pages using 1 worker (9/9) in 635.9ms
✓ Finalizing page optimization in 7.7ms

Route (app)
┌ ○ /
├ ○ /_not-found
├ ○ /dashboard
├ ○ /data-ingestion
├ ○ /inventory
├ ○ /login
├ ○ /predictions
└ ○ /ventas-historicas

○  (Static)  prerendered as static content
```

#### Startup Logs
```
✓ Starting...
✓ Ready in 316ms

▲ Next.js 16.1.6
- Local:         http://localhost:3000
- Network:       http://172.31.46.49:3000
```

### Build Artifacts

#### Frontend Build
- **Build Time:** 14.7 seconds
- **Build Tool:** Next.js 16.1.6 with Turbopack
- **Output Directory:** `/home/ubuntu/Oceanic-Demand-Forecast/frontend/src/.next`
- **Build Size:** Optimized production build with static generation
- **Package Count:** 593 audited packages
- **Security Status:** 6 vulnerabilities identified (review required)

#### Backend Package Status
- **Python Version:** 3.9+
- **Framework:** FastAPI
- **ASGI Server:** Uvicorn
- **Status:** All dependencies installed

### Deployment Timeline

1. **Instance Launch:** EC2 t2.medium instance running
2. **Repository Setup:** Code cloned and initialized
3. **Backend Build:** FastAPI application compiled
4. **Frontend Build:** Next.js production build completed (14.7s)
5. **PM2 Configuration:** Both services registered with process manager
6. **Service Restart:** Frontend and backend restarted after configuration
7. **Verification:** All endpoints responding correctly

### Monitoring Information

#### Process Management
- **Process Manager:** PM2
- **Restart Policy:** Automatic on failure
- **Logging:** Centralized in `/home/ubuntu/.pm2/logs/`
- **Startup:** Configured with `pm2 startup` for automatic boot recovery

#### Resource Utilization
- **Backend CPU:** 0% (idle)
- **Backend Memory:** 233.6MB
- **Frontend CPU:** 0% (idle)
- **Frontend Memory:** 22.1MB
- **Total Memory Used:** ~256MB (well within t2.medium limits)

#### Log Files Location
- Backend Output: `/home/ubuntu/.pm2/logs/backend-out.log`
- Backend Errors: `/home/ubuntu/.pm2/logs/backend-error.log`
- Frontend Output: `/home/ubuntu/.pm2/logs/frontend-out.log`
- Frontend Errors: `/home/ubuntu/.pm2/logs/frontend-error.log`

### Key Deployment Metrics

| Metric | Value | Status |
|--------|-------|--------|
| Application Availability | 100% |  Operational |
| Frontend Load Time | ~316ms |  Acceptable |
| Backend Response Time | <200ms |  Fast |
| API Endpoints | 6+ Active |  All Working |
| Database Tables | 7 Tables |  Initialized |
| Frontend Build Status | Success |  Compiled |
| CORS Configuration | Enabled |  Resolved |
| File Upload Functionality | Working |  Operational |

### Troubleshooting & Solutions Applied

#### Issue 1: Module Not Found Error
- **Problem:** `Cannot find module '.next/server/middleware-manifest.json'`
- **Solution:** Ran `npm run build` to generate build artifacts
- **Result:** Resolved

#### Issue 2: CORS Policy Blocking Requests
- **Problem:** XMLHttpRequest blocked when uploading files to API
- **Solution:** Added CORS middleware to FastAPI with proper origin configuration
- **Result:** Resolved - File uploads now working

#### Issue 3: API URL Resolution
- **Problem:** Frontend using `localhost:8000` instead of public IP
- **Solution:** Updated `api.ts` to use environment variable with public IP
- **Result:**  Resolved - Cross-server communication established

### Maintenance Commands

```bash
# View application status
pm2 status

# View real-time logs
pm2 logs

# Restart all services
pm2 restart all

# Restart specific service
pm2 restart backend
pm2 restart frontend

# Check process details
pm2 show backend
pm2 show frontend

# Save process list
pm2 save

# Restart from saved configuration
pm2 resurrect
```

### Deployment Conclusion

The Oceanic Predict MVP has been successfully deployed on AWS EC2 infrastructure with:
-  Full-stack application operational
-  Frontend and backend communication established
-  All core features functional
-  Proper error handling and logging in place
-  Process management with PM2 for reliability
-  Ready for production monitoring and scaling

...

# 5. Sprint 3 Development

## 5.1 Sprint Goal

Sprint 3 focused on closing the product loop and delivering a complete, production-ready MVP. Building on the forecasting and inventory intelligence developed in previous sprints, this sprint added the remaining layers needed to make Oceanic Demand Forecast a self-contained decision-support platform.

The sprint targeted five key areas:

1. **Demand deviation alerts** — proactively notifying business owners when predicted demand deviates significantly from historical behavior, distinguishing surges from drops.
2. **Future inventory projection** — giving inventory managers a 30-day visual burn-down of stock per SKU, anchored to real Prophet forecast data and reorder thresholds.
3. **Data export** — allowing analysts to download forecast and inventory data as CSV for use in planning meetings and external reporting.
4. **Audit logs** — providing full traceability of every data upload and model execution, so analysts can monitor system activity and diagnose issues without accessing the database directly.
5. **Sales view** — a dedicated page for exploring historical sales with filters, KPI cards, and a ranked bar chart by SKU volume.

The sprint goal was to deliver an application that does not just display data, but actively guides every type of user — business owner, inventory manager, and data analyst — toward the right decision, with full visibility into what the system has done and why.
...

## 5.2 Functional Compliance Report

### Introduction

This section summarizes the planned functionalities for **Sprint 3** Final MVP product, evaluates the implementation status of each user story against its acceptance criteria, and documents the major technical decisions made during development.

...

### Sprint 03 User Stories Overview

|  |  |
|:-----:|:------:|
|  | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/1c9eef24-cedb-43d4-a7e1-642fe8af9303" /> /> |

> *Overview table of all User Stories planned for Sprint 03, including their IDs, descriptions, priorities, and status.*

---

### US-15 — Sales View 

> **As a business owner, I want to explore historical sales data in a dedicated view so that I can analyze past performance by product, store, and time period.**

#### Acceptance Criteria

- [x] The view displays a searchable and filterable table of sales transactions (by SKU, store, category, and date range)
- [x] The view displays three KPI cards: total units sold, total revenue, and top-selling SKU for the selected period
- [x] A bar chart shows units sold per SKU for the selected period, ranked by volume

#### Implementation Status: ✅ Implemented

#### Explanation

The Sales View provides a dedicated space for exploring historical transaction data without leaving the platform. Users can analyze performance across four time windows: last month, last 3 months, last 6 months, and all time, and also further filter by store and product category.

Three KPI cards summarize the selected period at a glance: total units sold, total revenue, and the top-selling SKU. A bar chart ranks SKUs by volume for the selected filters, making it easy to identify the highest-demand products. The full transactions table below can be filtered by SKU, store, category, and date range simultaneously.

#### Evidence

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Sales view displaying KPIs and business metrics| <img width="1300" alt="image" src="https://github.com/user-attachments/assets/d6853be2-d7ef-432b-bfda-18107caff012" /> |
| 2 | Sales trend ordered by volume and filtering controls | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/bfb04c17-1498-4f5a-992a-117c98ecdc36" /> |
| 3 | Historical transactions table|<img width="1300" alt="image" src="https://github.com/user-attachments/assets/6a00feb7-6cd0-4365-ac3a-7104fc75cf51" /> |

---

### US-17 — Demand Prediction Alerts

> **As a business owner, I want to receive alerts when predicted demand deviates significantly from expected levels so that I can respond proactively**

#### Acceptance Criteria

- [x] The system identifies SKUs whose predicted demand deviates significantly from their recent historical behavior
- [x] Each alert displays the affected SKU, the deviation percentage, and whether it represents a demand surge or drop
- [x] Demand alerts are visible on the dashboard, visually differentiated from existing stockout alerts


#### Implementation Status: ✅ Implemented

#### Explanation

Demand prediction alerts are displayed on the Dashboard as a dedicated card, visually separated from the existing stockout alerts. The system compares each SKU's Prophet forecast against its recent historical average to detect significant deviations, classifying them as demand surges or drops.

Each alert shows the affected SKU, the deviation percentage, and its severity level — **Crítico** for SKUs with the largest deviations, and **Atención** for SKUs that show early warning signals. A contextual guidance panel explains how to read and interpret the alerts, making the feature accessible to business owners without a data background.

#### Evidence

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Demand Prediction Alerts card in Dahboard view | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/bbd601c9-d33a-496f-b35c-fd4b3471bb98" />|
| 2 | Helpful Insight on how to read and interpret the alerts | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/d8dd8297-dc79-443f-9717-d1aa585fc59d" /> |
| 3 | "Crítico" and "Atención" alerts on each identified SKU| <img width="1300" alt="image" src="https://github.com/user-attachments/assets/0e63b1a6-faf2-4d58-b93c-9297638e0253" /> |

---

### US-18 — Future Inventory Projection

> **As an inventory manager, I want to see how stock levels are projected to evolve over the next 30 days so that I can plan replenishment more accurately.**

#### Acceptance Criteria

- [x] The system projects stock evolution per SKU over the next 30 days using demand forecasts and current inventory levels
- [x] The projection identifies periods where stock is expected to fall below the reorder point
- [x] Results are displayed as a line chart on the inventory page with a visual reference for the reorder threshold

#### Implementation Status: ✅ Implemented

#### Explanation

The inventory projection feature is accessible through a dedicated **Vista Proyección** toggle on the inventory page. It displays a burn-down chart per SKU built from real Prophet daily forecast values fetched from `/api/predictions`, subtracting projected demand day by day from the current available stock.

SKUs are pre-loaded sorted by urgency and those already below or nearest to their reorder point appear first. Each mini chart visually marks the exact day the stock line crosses the reorder threshold and the estimated day of stockout. Clicking any chart expands it into a full-size view with stock stats, lead time, and reorder point displayed alongside the detailed projection curve.

A SKU filter allows the user to isolate a single product and focus on its 30-day outlook without leaving the page.

#### Evidence

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Inventory Projection Tab | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/61627b97-cc00-4ca6-987f-d9494296a264" /> |
| 2 | Mini charts showing reorder crossover marker and stockout day per SKU | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/b1e79ac8-fc63-40ad-b5bb-20a2ac76a725" /> |
| 3 | Expanded detail view on click of any mini chart | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/00a02590-5f82-4bbc-9850-91e168f3fa4f" /> |

---

### US-19 — Report Export

> **As a data analyst, I want to export dashboard results in CSV format so that I can share findings and support planning meetings outside the platform.**

#### Acceptance Criteria

- [x] The user can download forecast data in CSV format from the predictions page
- [x] The user can download inventory data in CSV format from the inventory page
- [x] Downloaded files contain accurate data matching what is currently displayed on screen

#### Implementation Status: ✅ Implemented

#### Explanation

CSV export is available across three pages of the platform. A download button is present on the **Predicciones**, **Ventas Históricas**, and **Inventario** views, allowing users to export forecast results, historical sales transactions, and inventory analysis without any additional configuration.

#### Evidence

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | "Predicciones" button | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/fdbf36b1-a870-4989-b66a-28f2d379e28e" /> |
| 2 | "Ventas Historicas" button | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/104c24cd-cd4b-4da0-b344-25371ab2a655" /> |
| 3 | "Inventario" button |  <img width="1300" alt="image" src="https://github.com/user-attachments/assets/d769e344-55ea-419b-b298-3e1a934c1ce4" /> |

---

### US-20 — Audit Logs

> **As a data analyst, I want to review logs of data loads and model execution history so that I can monitor system activity and diagnose issues.**

#### Acceptance Criteria

- [x] The system records each data upload with: filename, date, status, and number of records processed
- [x] The system records each ML model execution with: execution date and resulting accuracy metric
- [x] Records are accessible through a dedicated view in the interface

#### Implementation Status: ✅ Implemented

#### Explanation

A dedicated **Audit Logs** page provides full traceability of all system activity without requiring direct database access. The page is organized into two tabs.

The **Data Uploads** tab records every file ingestion with its filename, upload date, file type, processing status, and number of records saved — giving analysts a clear history of what data entered the system and when.

The **Model Executions** tab logs each Prophet training run with its execution date and the resulting accuracy metrics, so analysts can track model performance over time and correlate forecast quality with specific data uploads.

#### Evidence

| Order | Description | Result |
|------:|:------------|:------:|
| 1 | Audit logs view | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/19be8efc-ded8-4d97-a094-3afadf58d5dd" /> |
| 2 | Data uplaod tab| <img width="1300" alt="image" src="https://github.com/user-attachments/assets/eecb35b1-8c70-4605-ab41-e5505aec8c42" /> |
| 3 | Model Executions tab | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/854e164c-4b36-4d28-ae1d-b51e730186dd" /> |

---

## 5.3 Technical Management

The team continued using GitHub for source code versioning and parallel development throughout Sprint 3, maintaining the standardized branching convention established in Sprint 2.

The workflow followed these practices:

- **Feature branching** was enforced for every User Story, bug fix, and technical task. No direct commits to `main` were made.
- A consistent **naming convention** was applied across all branches: `feat/` for new functionality, `fix/` for bug corrections, and `chore/` for technical or CI tasks.
- All changes were integrated into `main` exclusively through **Pull Requests**, enabling peer review before merging.
- Commits were written with clear, descriptive messages following a `type(scope): description` format to document development progress.

#### Pull Requests — Sprint 3

| PR | Branch | Description |
|---|---|---|
| #53 | `feature/dashboard-sales-view` | US-15 — Sales view with KPIs, filters and bar chart |
| #54 | `feat/InventoryProjection` | US-18 — Stock projection view with Prophet burn-down charts |
| #57 | `feature/us-20-audit-logs` | US-20 — Audit logs for data uploads and model executions |
| #58 | `fix/general-fixes` | General fixes — KPI layout, MAPE display, notification persistence |
| #59 | `feat/report-export` | US-19 — CSV export on predictions and inventory pages |
| #60 | `feature/demand-prediction-alerts` | US-17 — Demand deviation alerts on dashboard |
| #61 | `chore/sprint-3-tests` | Automated tests for Sprint 3 user stories (US-15, 17, 18, 19, 20) |

#### CI/CD Pipeline

The GitHub Actions pipeline introduced in Sprint 2 continued running on every Pull Request throughout Sprint 3. Test coverage was extended in PR #61 to include all Sprint 3 user stories:

- **Backend:** `pytest` — unit and integration tests covering validation, inventory analysis, and API endpoints.
- **Frontend:** `Jest` — component tests for the inventory, alerts, predictions, sales, and audit logs pages.

#### Sprint 3 Code Completeness

All source code corresponding to the Sprint 3 deliverables is consolidated in the `main` branch of the repository. This includes:

- The backend API with all Sprint 3 endpoints (demand alerts, audit logs, CSV export)
- The frontend application (sales view, inventory projection, demand alerts dashboard card, audit logs page, CSV export buttons)
- The complete Prophet ML pipeline with background execution, accuracy metrics, inventory analysis, and demand deviation detection

The repository reflects the complete, deployable state of the final Sprint 3 deliverable.
...

# 6. Project Management

## 6.1 Repository and Backlog
Here are the links for the repository's source code and the project backlog:
* [Github Repository](https://github.com/Bosnape/Oceanic-Demand-Forecast)
* [Updated Backlog - Sprint 3 closed](https://github.com/users/Bosnape/projects/4/views/1)

## 6.2 Weekly Meetings
The weekly meetings with the Product Owner for this Sprint are listed [here](https://github.com/Bosnape/Oceanic-Demand-Forecast/wiki/Weekly-meetings).