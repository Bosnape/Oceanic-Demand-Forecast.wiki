# 1. Business Case

## 1.1 Project Viability

### Technical Viability

Oceanic Demand Forecast is built entirely on proven, production-grade open-source technologies. The backend runs on FastAPI and Python, the forecasting engine uses Meta's Prophet library, the database is PostgreSQL with SQLAlchemy, and the frontend is built on Next.js 16 with React. All components were successfully deployed on an AWS EC2 t2.medium instance running Ubuntu 20.04, confirming that the infrastructure requirements are achievable within the constraints of a standard cloud environment.

The Prophet pipeline processes 35 SKUs with ~68,000 historical sales records in a single background run without blocking the API or degrading user experience. The system handles concurrent data uploads, background model training, inventory analysis, and real-time dashboard queries simultaneously — demonstrating that the architecture is technically sound for the SME use case it targets.

The CI/CD pipeline (GitHub Actions) validates the full stack on every push, ensuring that the codebase remains deployable at all times. Automated test coverage reaches 97% on the core inventory analysis module and 94% on the alerts component, confirming that the business logic is stable and regression-safe.

**Technical viability conclusion:** The platform is technically viable. All planned functionalities were implemented and deployed successfully across three sprints without requiring infrastructure changes or architectural pivots.

---

### Operational Viability

The platform is designed for SME operations managers and business owners with no data science background. The usability testing conducted in Sprint 3 with 5 real users confirmed that all core tasks can be completed without training: data upload averaged 2:05 minutes, inventory alert identification averaged 45 seconds, and sidebar navigation averaged 12.4 seconds. The overall satisfaction score was 4.4 out of 5.

The onboarding friction is minimal — users only need to upload two CSV files (sales history and inventory snapshot) to activate the full forecasting and alerting pipeline. No manual configuration, no column mapping, and no ML knowledge is required.

From an operational standpoint, the platform replaces manual Excel workflows and reactive ERP-based decisions with a proactive, data-driven system. The audit logs feature provides full traceability of all system activity, and the CSV export functionality ensures that forecast outputs can be integrated into existing planning workflows without disrupting current operations.

**Operational viability conclusion:** The platform is operationally viable for its target segment. The usability results confirm that the intended users can adopt and operate the system independently from day one.

---

### Financial Viability

#### Pre-Operational Investment

| Category | Subtotal (COP) |
|----------|---------------|
| Personnel (940 hours × $28,400/hour) | $26,676,000 |
| Equipment (4 development laptops) | $8,000,000 |
| Digital Licenses | $3,500,000 |
| Transportation | $840,000 |
| Intellectual Property Registration | $1,800,000 |
| Marketing (2 launch campaigns) | $1,400,000 |
| **Total Pre-Operational** | **$42,216,000** |

#### Monthly Operating Costs

| Type | Amount (COP) |
|------|-------------|
| Fixed costs | $5,150,000 / month |
| Variable cost per client | $90,000 / client |

#### Revenue Model

| Metric | Value (COP) |
|--------|------------|
| Price per client | $250,000 / month |
| Gross margin per client | $160,000 / month |
| Break-even point | 32 clients |

#### Break-Even Analysis

At $250,000 per client per month and $90,000 in variable cost per client, the contribution margin per client is $160,000. With fixed monthly costs of $5,150,000, the break-even point is reached at **32 active clients** ($5,150,000 ÷ $160,000 = 32.2).

Recovering the full pre-operational investment of $42,216,000 at a net margin of $160,000 per client requires approximately **264 client-months** of operation — achievable within 9 months with a stable base of 30 clients, or within 6 months with 44 clients.

The marginal cost of adding a new client is low ($90,000/month in variable costs), and the infrastructure scales horizontally on AWS without requiring proportional cost increases. This gives the model high growth potential as the client base expands.

**Financial viability conclusion:** The project is financially viable. The break-even point is achievable within a realistic early-adoption scenario, the contribution margin per client is positive, and the unit economics improve as the client base grows due to the low marginal cost structure.

---

## 1.2 Conclusions

Oceanic Demand Forecast successfully delivered a complete, production-ready MVP across three sprints. The platform transforms raw transactional data stored in ERP systems into actionable predictive intelligence — demand forecasts, stockout alerts, inventory projections, and model accuracy metrics — without requiring any data science expertise from the end user.

**Technically**, the architecture proved stable and scalable. The Prophet-based forecasting pipeline, the inventory analysis engine, and the real-time alerting system all operate reliably in a deployed AWS environment. The CI/CD pipeline and automated test suite ensure that the codebase is maintainable and regression-safe going forward.

**Operationally**, the usability testing confirmed that the platform meets its core promise: SME business owners and operations managers can upload their data, interpret the forecasts, identify stockout risks, and export results — all within minutes, without training. The 4.4/5 satisfaction score and 100% task success rate on four of five tested tasks validate the product-market fit for the target segment.

**Financially**, the model is viable. With a break-even point of 32 clients, a positive contribution margin of $160,000 per client per month, and a low marginal cost structure, the platform has a credible path to profitability. The pre-operational investment of $42.2M COP is recoverable within 6 to 9 months under realistic adoption scenarios for the Colombian SME market.

The platform addresses a real and quantifiable problem — Colombian SMEs losing revenue to stockouts and tying up capital in slow-moving inventory due to a lack of accessible predictive tools. Oceanic Demand Forecast closes that gap with a solution that is technically sound, operationally simple, and financially sustainable.

---

# 2. Usability Testing Results

This section details the execution, analysis, and concrete action plan derived from the usability testing sessions conducted for **Oceanic Demand Forecast**, based on the testing protocol planned during Sprint 2.

---

# 2.1 Protocol Execution Evaluation

## Protocol & Methodology

### Were all defined tasks applied exactly as planned?
Yes. All 5 tasks (**Data Ingestion, Prediction Exploration, Stock Alert Identification, Dashboard Overview Comprehension, and Sidebar Navigation**) were executed without altering instructions, scenarios, or follow-up questions.

### Were target audience representatives recruited and tested?
Yes. We selected and tested 5 real individuals to conduct the usability tests.

### Were post-task and follow-up interview questions formulated correctly?
Yes. Qualitative interviewing (pre-task, post-task questions) and the 5-point post-session satisfaction scale were rigorously applied at the end of each session.

---

## Analysis & Results

### Was the expected data collected?
Yes. We recorded **Time-on-Task**, **Effectiveness (success rate)**, user feedback, and friction points documented via the **Think Aloud methodology**.

### Was the results analysis correct and congruent?
Yes. Performance data was validated against Sprint 2 success criteria, establishing a clear separation between quick visual fixes (Sprint 3) and high-complexity enhancements (Sprint 4).

---

# 2.2 Real Participant Log

To carry out these usability tests, 5 individuals volunteered to interact with the platform:

- **User 1 (U1):** Person 1
- **User 2 (U2):** Person 2
- **User 3 (U3):** Person 3
- **User 4 (U4):** Person 4
- **User 5 (U5):** Person 5

---

# 2.4 Quantitative Results Matrix

| Task / Hypothesis | Metric Measured | User 1 | User 2 | User 3 | User 4 | User 5 | Aggregated Metric | Met Sprint 2 Success Criteria? |
|---|---|---|---|---|---|---|---|---|
| **T1: Data Upload**<br>(Goal: < 3:00 min / State ID) | Success (Y/N)<br>Time<br>State ID | Yes<br>2:10 min<br>Yes | Yes<br>1:45 min<br>Yes | Yes<br>2:30 min<br>Yes | Yes<br>1:55 min<br>No | Yes<br>2:05 min<br>Yes | **100% Success**<br>Avg: 2:05 min<br>80% State ID | **YES**<br>- Success: 5/5 (Goal ≥ 4/5)<br>- Time: 5/5 (Goal ≥ 4/5)<br>- Status: 4/5 (Goal ≥ 3/5) |
| **T2: Predictions Exploration**<br>(Goal: 1:00-2:00 min / Trust) | Success (Y/N)<br>Time<br>Trust | Yes<br>1:15 min<br>Yes | Yes<br>1:05 min<br>Yes | Yes<br>1:50 min<br>Yes | No<br>2:15 min<br>No | Yes<br>1:20 min<br>Yes | **80% Success**<br>Avg: 1:33 min<br>80% Trust | **YES**<br>- Success: 4/5 (Goal ≥ 4/5)<br>- Time: 4/5 (Goal ≥ 4/5)<br>- Trust: 4/5 (Goal ≥ 3/5) |
| **T3: Inventory Alerts**<br>(Goal: 30s-90s / Action Explain) | Success (Y/N)<br>Time<br>Action Exp. | Yes<br>45 s<br>Yes | Yes<br>35 s<br>Yes | Yes<br>55 s<br>Yes | Yes<br>40 s<br>Yes | Yes<br>50 s<br>No | **100% Success**<br>Avg: 45 sec<br>80% Action | **YES**<br>- Success: 5/5 (Goal ≥ 4/5)<br>- Time: 5/5 (Goal ≥ 4/5)<br>- Action: 4/5 (Goal ≥ 3/5) |
| **T4: Dashboard Overview**<br>(Goal: 1:00-2:00 min / Deltas) | Success (Y/N)<br>Time<br>Deltas ID | Yes<br>1:10 min<br>Yes | Yes<br>0:55 min<br>Yes | Yes<br>1:30 min<br>Yes | Yes<br>1:15 min<br>No | Yes<br>1:05 min<br>Yes | **100% Success**<br>Avg: 1:11 min<br>80% Deltas | **YES**<br>- Success: 5/5 (Goal ≥ 4/5)<br>- Time: 5/5 (Goal ≥ 4/5)<br>- Deltas: 4/5 (Goal ≥ 3/5) |
| **T5: Sidebar Navigation**<br>(Goal: < 30s / Expectation) | Success (Y/N)<br>Time<br>Expectation | Yes<br>12 s<br>Yes | Yes<br>8 s<br>Yes | Yes<br>18 s<br>Yes | Yes<br>10 s<br>Yes | Yes<br>14 s<br>Yes | **100% Success**<br>Avg: 12.4 sec<br>100% Expectation | **YES**<br>- Success: 5/5 (Goal ≥ 4/5)<br>- Time: 5/5 (Goal ≥ 4/5)<br>- Expectation: 5/5 (Goal ≥ 3/5) |

---

# 2.5 Qualitative Comments and Frictions Analysis

| User | Highlighted Pre-Question Comments | Frictions & Confusion Logged During Tasks | Post-Question Remarks |
|---|---|---|---|
| **U1** | Relies on manual Excel workflows. Expects the system to flag file formatting errors. | Confused during T2 by prediction interval bounds and was unsure about how to read the chart. | "File upload statuses are clear. I'd love to see a simple download/export button for the projections." |
| **U2** | Used to rigid, outdated ERP tools. Wants seamless upload without mapping columns manually. | In T4, requested that the critical stockout alerts stand out visually instead of plain text. | "The Dashboard gives me a full operations summary in 1 minute. I love the delta growth metric." |
| **U3** | Restocks inventory based on the last two weeks of historical sales. | Had minor issues switching between the table and projection tabs in the inventory view (T3). | "I would definitely trust these forecasts to make inventory buying decisions. Very clear." |
| **U4** | Spots stockouts by walking store aisles or using simple legacy ERP warnings. | In T2, missed the time limit because searching for predictions required typing the exact SKU ID. | "Ingestion is quick, but if my file fails, the app should offer a download sample template." |
| **U5** | Relies on emails and static sheets. Expects real-time, interactive trend graphs. | Experienced small delays in T1 figuring out if the file was done processing. | "The Historical Sales rank is great. I located the top-selling products in under 15 seconds." |

---

# 2.6 Post-Session Usability Scale

At the end of their sessions, participants rated the platform from **1 (Strongly Disagree)** to **5 (Strongly Agree)**.

| Statements / Questions | U1 | U2 | U3 | U4 | U5 | General Average |
|---|---|---|---|---|---|---|
| I always knew where I was within the platform. | 4 | 5 | 4 | 4 | 5 | 4.4 / 5.0 |
| The information presented was clear and understandable. | 4 | 4 | 4 | 3 | 5 | 4.0 / 5.0 |
| I would use this platform regularly to manage my business. | 5 | 5 | 5 | 4 | 5 | 4.8 / 5.0 |
| I consider the time to complete the tasks reasonable. | 5 | 5 | 4 | 4 | 5 | 4.6 / 5.0 |
| I would feel comfortable using this platform without additional training. | 4 | 5 | 4 | 4 | 4 | 4.2 / 5.0 |
| **AVERAGE TOTAL SCORE** | **4.4** | **4.8** | **4.2** | **3.8** | **4.8** | **4.4 / 5.0** |

---

## Final Open-Ended Question Responses

### Question
**Is there anything you would change or add to the platform so that it better fits your way of working?**

- **U1:** "Exporting projected inventory directly to CSV will save me hours of manual copying."
- **U2:** "Urgent stockout alert badges should use high-contrast red/yellow warning colors."
- **U3:** "The dashboard has all key operational metrics in one screen."
- **U4:** "Adding a 'download sample file' link in the data ingestion panel would be very helpful."
- **U5:** "Fast and responsive. It runs way smoother than our current corporate ERP."

---

# 2.7 UI Action Plan (Corrective Measures)

Based on the quantitative and qualitative feedback, we categorized the UI changes by implementation complexity.

---

## A. Simple Adjustments Deployed Immediately (Sprint 3)

### Redesigned and Integrated Export Button (US-19)
Added styled, explicit **"Export Inventory"** and **"Export Predictions"** buttons with labels in their corresponding views to satisfy CSV export demand.

### Semantic Alert Badges
Refactored stockout warnings into color-coded badges:
- **Red:** High-urgency risk
- **Yellow:** Warning risk

### Contextual Tooltips
Added interactive hover cards to explain delta percentages (`+9.2%`) and bounds within forecast charts.

---

## B. Highly Complex Enhancements Planned for a Hypothetical Sprint 4 (User Stories)

These high-level functionalities require advanced database checks, asynchronous tracking, and search algorithms.

---

### [NEW] US-20: Data Ingestion with Template Download and Detailed Formatting Alerts

#### User Story
As an **Operations Planner**,  
I want to download a CSV sample file and see an animated progress bar highlighting file verification status,  
so that formatting errors are detected and resolved immediately before running the forecasts.

#### Acceptance Criteria
- Implement a **"Download Template File"** link for Inventory and Sales datasets.
- Ingestion validation modal must:
  - Turn **green** upon success.
  - Turn **red** displaying the exact row numbers containing format issues.

---

### [NEW] US-21: Predictive Auto-complete Search (Fuzzy Search) for Predictions

#### User Story
As a **Demand Analyst**,  
I want to type a partial product name or SKU ID and see predictive dropdown suggestions,  
so that I don't have to manually type or look up the exact code (e.g. `FOODS_3_090`) to view its demand forecast.

#### Acceptance Criteria
- Display a search suggestion list as soon as 3 characters are typed.
- Support matching by:
  - Product name strings
  - SKU numerical keys

---

# 2.8 Usability Testing Evidence Gallery

To prove the methodological execution of the tests, synchronous sessions were held with 5 real users.

| User | Evidence Screenshot |
|---|---|
| **User 1 (U1)** | <img src="https://github.com/user-attachments/assets/1d00ca67-e367-43d6-b2fe-6a96f1e873d9" width="220"/> |
| **User 2 (U2)** | <img src="https://github.com/user-attachments/assets/9bb052dd-6807-40bd-858a-66568d59fd96" width="220"/> |
| **User 3 (U3)** | <img src="https://github.com/user-attachments/assets/9bb052dd-6807-40bd-858a-66568d59fd96" width="220"/> |
| **User 4 (U4)** | <img src="https://github.com/user-attachments/assets/2377ee1d-fbd9-410a-9554-1c7073b68ce4" width="220"/> |
| **User 5 (U5)** | <img src="https://github.com/user-attachments/assets/ca838bb6-470e-412c-bf90-dde7c127ffee" width="220"/> |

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



### Sprint 03 User Stories Overview

|  |  |
|:-----:|:------:|
|  | <img width="1300" alt="image" src="https://github.com/user-attachments/assets/1c9eef24-cedb-43d4-a7e1-642fe8af9303" /> |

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
| 2 | Data upload tab| <img width="1300" alt="image" src="https://github.com/user-attachments/assets/eecb35b1-8c70-4605-ab41-e5505aec8c42" /> |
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


# 6. Project Management

## 6.1 Repository and Backlog
Here are the links for the repository's source code and the project backlog:
* [Github Repository](https://github.com/Bosnape/Oceanic-Demand-Forecast)
* [Updated Backlog - Sprint 3 closed](https://github.com/users/Bosnape/projects/4/views/1)

## 6.2 Weekly Meetings
The weekly meetings with the Product Owner for this Sprint are listed [here](https://github.com/Bosnape/Oceanic-Demand-Forecast/wiki/Weekly-meetings).