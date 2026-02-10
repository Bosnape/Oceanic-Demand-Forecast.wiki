# 1. Project Overview

## 1.1 Problem Description and Proposed Software Solution

**Problem Description:** Colombian small and medium-sized enterprises (SMEs), or PYMEs in Spanish, generate substantial operational data through their ERP systems, yet they lack the tools to transform this information into strategic insights. Usually, the data remains underutilized, serving primarily for compliance and historical record-keeping rather than guiding future business decisions. This gap in predictive capability creates significant operational and financial challenges that directly impact profitability and sustainable growth.

Companies regularly face lost sales opportunities due to stockouts when customer demand exists, but products are unavailable. At the same time, they struggle with capital tied up in slow-moving inventory that occupies valuable warehouse space without generating returns. Without the ability to anticipate demand patterns, purchasing decisions tend to be reactive, resulting in rushed orders at higher costs or excess stock that eventually requires markdowns. Moreover, the absence of cash flow forecasting leaves SMEs exposed to liquidity pressures, unable to properly anticipate incoming revenue and upcoming obligations. This uncertainty limits their ability to plan investments, negotiate favorable payment terms, and maintain financial stability during market fluctuations.

**Software Solution:** The proposed solution is a web-based analytics platform designed to convert historical operational data into actionable business intelligence using machine learning. The solution offers flexible data integration, where companies can upload files manually through CSV or Excel formats, or connect directly to their Oceanic ERP system via API for automated data synchronization.

The platform's predictive engine employs algorithms like Prophet to identify seasonal trends and XGBoost to analyze complex variable relationships, drawing on historical sales, inventory, and financial information. It delivers forecasts in three key areas: product demand by SKU, inventory optimization with recommended reorder points, and cash flow projections. Users can interact with these insights through an intuitive dashboard that presents clear visualizations, sends timely alerts about potential stockouts or overstock situations, and enables report generation for planning purposes. The system accommodates different user needs, from business owners seeking a strategic overview to inventory managers requiring detailed product-level guidance, ensuring that valuable predictions reach the right people in accessible formats.

## 1.2 Project Team and Roles

| Name | Institutional Email | Photo | Role |
|------|---------------------|-------|------|
| Pablo Cabrejos | pcabrejosm@eafit.edu.co | <img width="100" height="115" alt="Pablo" src="https://github.com/user-attachments/assets/077cae21-54e9-42a0-adab-27f9929ff1b4" /> | Scrum Master |
| Maria Alejandra Ortiz | maortizc2@eafit.edu.co | <img width="100" height="110" alt="Alejandra" src="https://github.com/user-attachments/assets/2f447fbc-e654-44c2-9682-b1d32e85aa44" />| Frontend Developer |
| Martin Vanegas | mvanegaso1@eafit.edu.co | <img width="100" height="100" alt="Martin" src="https://github.com/user-attachments/assets/000be0f3-9bb7-4ebc-bff6-f48615544bc1" /> | Backend Developer |
| Valentina Zapata | vzapatag5@eafit.edu.co | <img width="100" height="100" alt="Valentina" src="https://github.com/user-attachments/assets/cbc1b1d3-997f-44c5-97c5-d3f1b87bc5fa" />  | UX Designer |
| Juan Felipe Florez | jfflorezg@eafit.edu.co | <img width="100" height="115" alt="Felipe" src="https://github.com/user-attachments/assets/fbe12011-60f6-48d8-ae2c-817770e65e69" /> | Tester/QA |

## 1.3 Target Audience and System Context

The platform is designed to serve multiple stakeholders within SME organizations, each with distinct needs and perspectives on business intelligence. The primary user groups consist of:

* **Business Owners/General Managers (SMEs):** These are the primary decision-makers responsible for overall business strategy and planning within small and medium-sized enterprises. They need clear, actionable insights that drive strategic choices without requiring deep technical expertise to interpret. Their main concerns center on profitability, identifying growth opportunities, and maintaining healthy cash flow that sustains operations and enables expansion.

* **Inventory Managers:** Inventory managers oversee stock optimization and make critical reorder decisions that balance supply with demand. They require timely visibility into current inventory levels alongside reliable forecasts of future demand patterns. Their primary objective is preventing stockouts that result in lost sales while simultaneously avoiding excess inventory that ties up valuable working capital and warehouse space.

* **Financial Accountants and Accounting Assistants:** Financial accountants manage financial record-keeping, reporting, and compliance with accounting standards and tax regulations. They need access to accurate transactional data and financial projections to prepare financial statements, manage accounts payable and receivable, and ensure regulatory compliance. Accounting assistants support these processes by handling data entry, reconciliation tasks, and generating routine financial reports. Both roles benefit from cash flow predictions and financial trend analysis that inform budgeting and financial planning decisions.

* **Data Analysts/Operations Managers:** Data analysts and operations managers are the technical users within the client organization who serve as the primary system administrators. They handle data uploads through CSV or Excel files, configure the API connection to their Oceanic ERP system, and monitor data quality to ensure information is flowing correctly into the platform. Their responsibilities include validating that uploaded data appears accurate, interpreting dashboard insights for other team members, and serving as the main point of contact with the platform's support team when issues arise.

Beyond the users who interact with the platform, the system operates within a broad technical ecosystem that enables data flow and processing capabilities. Regarding software systems, the platform works with:

* **Oceanic ERP:** Primary data source providing sales transactions, inventory records, and financial information through API connectivity
* **External data sources:** CSV and Excel files for supplementary data uploads or historical information imports when API integration is unavailable
* **Cloud infrastructure:** AWS or Azure services for hosting, data processing, and model execution at scale
* **Visualization libraries:** Recharts or D3.js powering the interactive dashboard components that present predictions and insights to users

As for hardware systems, the platform is meant to interact with:

* **Web browsers:** Desktop and mobile devices for platform access across different work environments
* **ERP servers:** Host operational data and provide connectivity through API endpoints that enable automated data synchronization
* **Cloud computing instances:** Handle computationally intensive tasks of machine learning model training and prediction generation, scaling resources dynamically based on processing demands

## 1.4 User Interaction Process

The platform supports distinct interaction workflows for each user role, ensuring that every stakeholder can access the insights and functionalities relevant to their responsibilities. The following describes how each type of user engages with the system throughout their typical work processes.

**Business Owner/General Manager:** Business owners begin their interaction by logging into the platform dashboard, where they immediately see a high-level overview of key performance indicators and predictive insights. The main view presents sales forecasts, inventory alerts, and cash flow projections in easily digestible visual formats. They can drill down into specific product categories or time periods to understand trends in greater detail, examining which products are performing well and which may require strategic adjustments. The system proactively displays alerts for potential stockouts or excess inventory situations that demand attention. When preparing for strategic planning meetings or board presentations, they can export comprehensive reports that synthesize the platform's predictions. They also have the ability to configure notification preferences, ensuring they receive alerts about critical business events through their preferred channels.

**Inventory Manager:** Inventory managers access the platform through the inventory optimization module, where they review current stock levels alongside predicted demand for each product. The system presents reorder point recommendations organized by SKU, highlighting which products require immediate attention and which have adequate coverage. They analyze lead time predictions and can examine historical supplier performance patterns that inform purchasing decisions. Based on the platform's seasonality forecasts, they adjust safety stock parameters to ensure adequate inventory during peak demand periods while avoiding overstock during slower months. The system's recommendations guide them in generating purchase orders, though the final decisions remain under their control. They continuously monitor return and devolution patterns to identify quality issues or products that consistently underperform expectations.

**Financial Accountant:** Financial accountants navigate to the financial dashboard, where they access comprehensive transactional data and projected financial metrics. They review historical sales and expense records to prepare financial statements and ensure accuracy in accounting books. The platform's cash flow predictions help them anticipate incoming payments and upcoming obligations, which supports accounts receivable and payable management. They can identify periods of potential liquidity constraints and plan accordingly with banking relationships or payment term negotiations. When preparing monthly or quarterly financial reports for management or regulatory authorities, they export detailed financial data and projections. They also monitor the alignment between actual financial performance and forecasted values to ensure the integrity of financial planning.

**Accounting Assistant:** Accounting assistants use the platform primarily for data validation and routine reporting tasks. They access transaction records to reconcile sales data with accounting entries, ensuring consistency between the ERP system and financial books. They generate standard financial reports on scheduled intervals, such as weekly sales summaries or monthly expense breakdowns, which they distribute to relevant stakeholders. When discrepancies or data quality issues appear, they flag these for review by the financial accountant or data analyst. They also assist in preparing supporting documentation for audits by extracting historical transaction details and financial trends from the platform.

**Data Analyst/Operations Manager:** Data analysts manage the data ingestion process by either uploading historical data through CSV or Excel files or configuring the API connection to the Oceanic ERP system for automated synchronization. They map data fields from their company's systems to the platform's required schema and validate data quality by checking for missing values, inconsistencies, or anomalies. They monitor the ETL pipeline execution and review model performance metrics such as prediction accuracy and error margins to ensure reliable insights. They configure business rules and thresholds specific to their company's operations, including custom alert triggers and automated data refresh schedules. When issues arise, they serve as the main point of contact with the platform's support team to resolve technical concerns.

## 1.5 Glossary of Terms

### Business and Operations Terms

**PYME (Pequeña y Mediana Empresa)**  
Small and medium-sized enterprise in Spanish. The primary target audience for this platform, representing Colombian businesses that generate operational data through ERP systems but lack advanced analytics capabilities.

**SKU (Stock Keeping Unit)**  
A unique identifier assigned to each distinct product in inventory. The fundamental unit for tracking sales, inventory levels, and generating demand forecasts.

**Stockout**  
A situation where customer demand exists for a product but it is unavailable in inventory, resulting in lost sales opportunities and potential customer dissatisfaction.

**Overstock**  
Excess inventory that ties up working capital and warehouse space without generating returns. Often requires markdowns or discounts to liquidate.

**Reorder Point**  
The inventory level at which a new purchase order should be placed to replenish stock before a stockout occurs, calculated based on lead time and projected demand.

**Lead Time**  
The time period between placing a purchase order with a supplier and receiving the products in inventory. A critical variable for inventory optimization calculations.

**Cash Flow Forecasting**  
The projection of future incoming revenue and outgoing obligations to anticipate liquidity needs and support financial planning decisions.

### Technical and System Terms

**ERP (Enterprise Resource Planning)**  
Integrated software system that manages core business processes including sales, inventory, purchasing, and accounting. Oceanic ERP serves as the primary data source for this platform.

**API (Application Programming Interface)**  
A set of protocols that enables automated data synchronization between the platform and the Oceanic ERP system, eliminating manual data entry.

**ETL Pipeline (Extract, Transform, Load)**  
The data processing workflow that extracts raw data from sources, transforms it into analytics-ready formats, and loads it into the database for analysis.

**Bronze-Silver-Gold Architecture**  
A three-tier data processing approach where Bronze represents raw ingested data, Silver contains validated and cleaned data, and Gold holds aggregated analytics-ready datasets.

**Dashboard**  
The interactive visual interface that presents key performance indicators, forecasts, alerts, and insights to users in easily digestible formats.

**RESTful API**  
The architectural style used for communication between the frontend and backend systems, enabling the web interface to request and receive data (usually in JSON format) through standardized HTTP methods.

### Machine Learning and Analytics Terms

**Demand Forecasting**  
The use of historical sales data and statistical algorithms to predict future customer demand for specific products over defined time periods.

**Prophet**  
A time series forecasting algorithm developed by Meta that excels at identifying seasonal patterns and trends in historical data, particularly suited for business forecasting applications.

**XGBoost**  
An advanced machine learning algorithm that analyzes complex relationships between multiple variables to improve prediction accuracy beyond simple time series methods.

**Time Horizon**  
The future period for which predictions are generated, configurable as weekly or monthly forecasts depending on business planning needs.

**Model Accuracy Metrics**  
Statistical measures that quantify prediction reliability, including MAE (Mean Absolute Error), RMSE (Root Mean Square Error), and MAPE (Mean Absolute Percentage Error).

**Seasonality**  
Recurring patterns in demand that correlate with calendar periods such as holidays, months, or seasons. Critical for accurate inventory planning.

**Model Retraining**  
The process of updating machine learning algorithms with new historical data to maintain prediction accuracy as business conditions and patterns evolve.

### Data and Quality Terms

**Data Validation**  
The process of checking uploaded data for completeness, correct formats, and logical consistency before processing to ensure prediction quality.

**Data Integrity**  
The assurance that data remains accurate, consistent, and reliable throughout collection, storage, processing, and analysis stages.

**Audit Trail**  
Complete logging of all data uploads, model executions, and system activities to ensure traceability and support compliance requirements.

**Model Versioning**  
Maintaining historical records of different machine learning model iterations along with their performance metrics to track improvements over time.

### User Roles and Responsibilities

**Business Owner / General Manager**  
Primary decision-maker focused on strategic planning, profitability, and growth. Requires high-level insights without technical complexity.

**Inventory Manager**  
Operations role responsible for stock optimization, reorder decisions, and balancing supply with demand to prevent both stockouts and overstock.

**Financial Accountant**  
Manages financial record-keeping, reporting, and compliance. Uses platform insights for cash flow management and budgeting decisions.

**Accounting Assistant**  
Supports financial processes through data entry, reconciliation, and routine report generation. Validates data consistency between systems.

**Data Analyst / Operations Manager**  
Technical administrator who manages data uploads, configures ERP connections, monitors data quality, and serves as the primary platform contact.

**Product Owner**  
Stakeholder from Oceanic who defines business requirements, prioritizes features, and validates that the platform meets SME needs.

### Software Development Terms

**MVP (Minimum Viable Product)**  
The initial version of the platform with core functionality sufficient to deliver value to users and validate the business concept.

**User Story**  
A description of a feature from the end-user perspective, typically following the format "As a [role], I want [capability] so that [benefit]."

**Sprint**  
A time-boxed development period (typically 1-4 weeks) during which the team completes a defined set of user stories and delivers working functionality.

**Story Point (SP)**  
A relative measure of effort required to complete a user story, used for planning and estimating development work.

**Acceptance Criteria**  
Specific, testable conditions that must be met for a user story to be considered complete and acceptable to stakeholders.

**Scrum Master**  
Team member responsible for facilitating the development process, removing obstacles, and ensuring the team follows agile practices.

**Product Backlog**  
A prioritized list of all desired features, enhancements, and fixes for the product, maintained and ordered by the Product Owner.

# 2. Requirements Analysis

## 2.1 Functional Requirements

### Data Ingestion and ERP Connectivity (3 FRs)
* FR-01: The system shall import historical data from user-provided CSV/Excel files.
* FR-02: The system shall connect via API to Oceanic ERP to synchronize sales and inventory data.
* FR-03: The system shall validate data integrity and completeness before processing.

### Data Processing and ML Prediction Modeling (5 FRs)
* FR-04: The system shall clean, normalize, and validate raw data.
* FR-05: The system shall train demand prediction models by SKU using time series algorithms.
* FR-06: The system shall generate demand forecasts with configurable time horizon (weekly/monthly).
* FR-07: The system shall calculate model accuracy metrics (MAE, RMSE, MAPE) on historical validation data.
* FR-08: The system shall allow model retraining when historical data is updated.
	
### Inventory Optimization (4 FRs)
* FR-09: The system shall calculate optimal reorder points based on lead times and projected demand.
* FR-10: The system shall identify SKUs at risk of stockout within the forecast horizon.
* FR-11: The system shall detect slow-moving inventory with immobilized capital.
* FR-12: The system shall project future inventory requirements by period.
	
### Visualization and Reporting (4 FRs)
* FR-13: The system shall present an interactive dashboard with demand forecasts, inventory levels, and alerts.
* FR-14: The system shall allow filtering visualizations by SKU, category, date range, and risk level.
* FR-15: The system shall visually highlight products with stockout or overstock alerts.
* FR-16: The system shall generate exportable reports in PDF/Excel with projections and recommendations.
	
### Persistence and Audit (3 FRs)
* FR-17: The system shall store historical data, forecasts, and alert events with complete traceability.
* FR-18: The system shall maintain versioning of predictive models with associated performance metrics.
* FR-19: The system shall log all data loads and model executions for audit purposes.
	
### Access Control (1 FR)
* FR-20: The system shall authenticate users and control access based on roles (admin and user).

## 2.2 Requirements Elicitation Process

To identify the system’s functional requirements, several elicitation techniques were applied in order to understand the business context, user needs, and the expected behavior of the system.

### Elicitation Techniques Used

**Interview with the Product Owner:** A semi-structured interview was conducted with the Product Owner to identify the main business problems related to sales and inventory management. During the interview, needs such as lack of visibility into future demand, risk of stock shortages, excess inventory of low-rotation products, and the need for automated alerts to support decision-making were identified.

**Prototyping:** Prototypes were used to visually represent the main system functionalities, such as the prediction dashboard and alert notifications. Prototyping enabled early validation to ensure that the information presented by the system would be clear and useful for the end user.

### Process details

**Participants Involved:** To align with specific enterprise requirements, the participation was restricted to the Product Owner (Oceanic) and the Development Team (us).

**Execution Dates:** The requirements elicitation activities were carried out during the initial phase of the project, prior to defining the MVP scope.

**Supporting Evidence:** As evidence of the requirements elicitation process, the following artifacts are provided:

* **Solution prototypes:** Check the [interface design](#5-interface-design)
* **Summaries of the interview/weeklys conducted:** Check the [weekly meetings](https://github.com/Bosnape/Oceanic-Demand-Forecast/wiki/Weekly-meetings)

### Outcomes

Based on the information collected through interviews, document analysis, and prototyping, the system’s functional requirements were defined. These functional requirements describe the expected behavior of the MVP and are presented in the corresponding section of the project documentation.

## 2.3 Competitive Analysis

| Application | Provider company | Cost model | Description | Limitations | Key differentiating factors of the proposed solution |
|-------------|------------------|------------|-------------|-------------|------------------------------------------------------|
| **Netstock** | Netstock Ltd. | Monthly / annual subscription based on number of SKUs, users, and modules | Platform specialized in demand planning and inventory optimization with ERP integrations | High cost for SMEs, complex interface, limited manual data upload, no cash flow forecasting | Focus on Colombian SMEs, lower cost, CSV/Excel upload support, demand & inventory + cash flow forecasting, intuitive interface |
| **Microsoft Power BI + Forecasting** | Microsoft Corporation | Monthly subscription per user (Pro / Premium) | Business intelligence and visualization tool with forecasting capabilities through advanced configuration | Not inventory-focused, requires technical knowledge, no built-in business alerts | Ready-to-use predictions, automatic alerts, ML integrated in backend, decision-oriented insights |
| **Zoho Inventory** | Zoho Corporation | Tiered monthly plans | Inventory management system with basic historical reports | Very limited predictive capabilities, no advanced ML, weak financial analysis | ML-based demand forecasting, strategic analytics focus, Bronze–Silver–Gold data architecture, predictive dashboards |

# 3. User Story Mapping and Product Backlog

## 3.1 User Story Mapping
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/f56dfdac-5c93-4b9b-ac7e-aa75783f634d" />

## 3.2 Product Backlog

Here is the [link](https://github.com/users/Bosnape/projects/4/views/1) to the product backlog.

## 3.3 Sprint 1 Planning

| User Story | Task Breakdown | Acceptance Criteria | Effort (SP) | Assigned To |
|-----------|---------------|---------------------|-------------|-------------|
| **Database setup** | - Create PostgreSQL database<br>- Define tables: raw_data, predictions, inventory_snapshot<br>- Setup SQLAlchemy models<br>- Basic migration script | - Database created and accessible<br>- Tables support required fields<br>- SQLAlchemy ORM configured<br>- Can insert/query test data | 3 SP | **Backend Dev 1** |
| **File upload API** (FR-01) | - POST /api/upload endpoint<br>- Accept CSV/Excel files<br>- Parse with pandas<br>- Store in raw_data table<br>- Return upload summary | - Accepts .csv and .xlsx files<br>- Parses and stores data successfully<br>- Returns row count and columns<br>- Handles basic errors (invalid file) | 5 SP | **Backend Dev 1** |
| **Data validation** (FR-03, FR-04) | - Check required columns exist (SKU, date, quantity, sales)<br>- Validate data types<br>- Handle missing values (drop or fill with 0)<br>- Return validation errors if critical issues<br>- Clean data directly in memory | - Rejects files missing required columns<br>- Converts dates to datetime<br>- Flags rows with issues<br>- Returns clear error messages<br>- Usable data ready for model | 5 SP | **Backend Dev 2** |
| **Basic ML prediction** (FR-05, FR-06) | - Implement simple forecasting (Prophet or moving average)<br>- Group data by SKU<br>- Generate 3-month forecast per SKU<br>- Store predictions in predictions table<br>- Trigger after upload | - Generates forecasts for uploaded SKUs<br>- Predictions include: SKU, date, forecasted_quantity<br>- Works for at least 10-20 SKUs<br>- Completes in reasonable time (<2 min for 50 SKUs)<br>- Handles SKUs with limited history | 13 SP | **Backend Dev 3** |
| **Predictions API** | - GET /api/predictions endpoint<br>- Filter by SKU (optional)<br>- Filter by date range (optional)<br>- Return JSON with predictions | - Returns all predictions if no filters<br>- Filters work correctly<br>- JSON format consistent<br>- Returns empty array (not error) if no data | 3 SP | **Backend Dev 3** |
| **Inventory API** | - GET /api/inventory endpoint<br>- Return current stock levels by SKU<br>- Calculate from latest upload data<br>- Simple aggregation (last known quantity) | - Returns current inventory per SKU<br>- Includes SKU name and quantity<br>- Sorted by SKU name<br>- Returns timestamp of data | 3 SP | **Backend Dev 2** |
| **Upload page** (FR-01) | - File upload component<br>- Drag & drop or file picker<br>- Show upload progress<br>- Display success message with row count<br>- Show validation errors if any | - User can upload CSV/Excel<br>- Progress indicator during upload<br>- Shows "X rows uploaded successfully"<br>- Displays validation errors clearly<br>- Prevents duplicate uploads | 5 SP | **Frontend Dev 1** |
| **Dashboard page** (FR-13) | - Create dashboard layout<br>- Summary cards (total SKUs, forecast period)<br>- Navigation to other pages<br>- Fetch and display basic stats from API | - Clean dashboard layout<br>- Shows key metrics<br>- Links to forecast and inventory pages work<br>- Updates after data upload | 5 SP | **Frontend Dev 1** |
| **Forecast chart page** (FR-13) | - Line chart (use Chart.js or Recharts)<br>- Show predictions for selected SKU<br>- SKU dropdown selector<br>- Display next 3 months forecast<br>- Simple, clear visualization | - Chart displays forecast data<br>- User can select different SKUs<br>- X-axis shows dates, Y-axis shows quantity<br>- Chart updates when SKU changes<br>- Shows "No data" if SKU has no forecast | 8 SP | **Frontend Dev 2** |
| **Inventory table page** (FR-13) | - Table showing all SKUs<br>- Columns: SKU, Current Stock, Next Month Forecast<br>- Highlight low stock (current < forecast)<br>- Basic sorting by column<br>- Search/filter by SKU name | - Table shows all inventory items<br>- Low stock items visually highlighted (red/yellow)<br>- Sorting works on click<br>- Search filters results in real-time<br>- Responsive table layout | 8 SP | **Frontend Dev 2** |
| **API integration & testing** | - Connect all frontend pages to backend APIs<br>- Test complete flow: upload → view predictions<br>- Fix bugs found during integration<br>- Basic error handling (network errors) | - Complete user journey works<br>- Data flows from upload to visualization<br>- Errors don't crash the app<br>- Loading states shown appropriately | 5 SP | **Whole Team** |

# 4. Architecture Design

## 4.1 MVP Scope

The MVP establishes the foundational predictive analytics platform that transforms SME operational data into actionable business intelligence. This initial version prioritizes core forecasting capabilities, seamless data integration, and intuitive user interfaces that deliver immediate value to business decision-makers. In this sense, the following areas comprise the core functionality of the MVP:

Data Integration and Management:
* CSV/Excel manual data upload with validation and error reporting
* API connection to Oceanic ERP for automated data synchronization
	
Predictive Intelligence Engine:
* Demand forecasting algorithm for monthly sales predictions 
* Inventory optimization calculations, including reorder point recommendations
* Model training pipeline using historical sales and inventory data
* Prediction accuracy metrics and confidence intervals
* Data preprocessing using validations, cleaning, etc.

User Interface and Insights Delivery:
* User authentication and role-based access control
* Interactive dashboard with sales forecasts and inventory projections visualizations
* Inventory alerts for potential stockouts and overstock situations
* Notification system for critical alerts

Quality Assurance and Testing:
* Unit testing to verify individual module functionality
* Integration testing to ensure data flows correctly from ERP to dashboard
* User Acceptance Testing (UAT) with real users to validate that insights support decision-making
	
Deployment and Infrastructure **(Possibility)**:
* Docker containerization for consistent deployment across environments
* Cloud server configuration (AWS/Azure/DigitalOcean)
* System monitoring and observability tools for tracking platform health

## 4.2 System Dimensions and Non-Functional Requirements

The platform must meet specific operational dimensions and quality attributes that ensure reliability, scalability, and user satisfaction. These non-functional requirements establish the foundation for a production-ready system capable of handling business demands while maintaining performance and data integrity.

Performance & Capacity:
* Expected concurrent users: 10-50 per client instance
* Total registered users per client: Up to 100
* SKUs per client: Up to 10,000 products
* Daily transaction volume: Up to 5,000 sales transactions per client
* File upload size limit: 50MB per CSV/Excel file
* Dashboard load time: Under 3 seconds for initial view
* Data ingestion processing: CSV/Excel files processed within 5 minutes
* Full catalog forecast (10,000 SKUs): Under 1 hour as batch process
* API response time: Under 2 seconds for 95% of requests

Availability & Reliability:
* System uptime: 99% availability
* Scheduled maintenance windows: Off-peak hours during weekends
* Data validation at ingestion to prevent corrupted data

Usability:
* Intuitive interface requiring minimal training (under 2 hours)
* Spanish language support as primary interface language
* Responsive design for desktop/laptop devices
* Clear, non-technical error messages and context-sensitive help
* Consistent navigation patterns across all modules

Compatibility:
* Browser support: Latest 2 versions of Chrome, Firefox, Safari, and Edge
* Oceanic ERP API integration
* Export formats: CSV, Excel, and PDF

## 4.3 Domain Modeling

The domain model represents the core business entities and their relationships within the predictive analytics platform. These entities capture the essential concepts from both the SME business context and the technical implementation required to deliver forecasting and inventory optimization capabilities.

Main domain entities:
* **Company:** The SME client organization using the platform. Serves as the container for all business data, ensuring proper data isolation in multi-tenant architecture.
* **User:** Individuals who interact with the platform with assigned roles (Business Owner, Inventory Manager, Financial Controller, Data Analyst). Contains authentication credentials and role-based permissions.
* **Product:** Individual inventory items with unique SKU identifiers, pricing, current stock levels, reorder points, and lead times. Primary subject of demand forecasts and optimization recommendations.
* **SalesTransaction:** Historical sales records capturing date, product, quantity, and pricing. Forms the training dataset for machine learning models and establishes demand patterns.
* **DataSource:** Configuration for data ingestion from Oceanic ERP API or manual CSV/Excel uploads. Manages connection settings and synchronization schedules.
* **ProcessedData:** Analytics-ready data that has been validated, cleaned, and transformed through the ETL pipeline (Bronze-Silver-Gold layers). Feeds both the ML models and dashboard visualizations.
* **Prediction:** Forecasts generated by ML models for specific products and time periods. Includes predicted demand, confidence intervals, and reorder recommendations.
* **Alert:** System-generated notifications about critical situations like potential stockouts or excess inventory. Delivered to users based on configured thresholds and business rules.

![ER Diagram](https://github.com/user-attachments/assets/598612a4-f4f2-4146-b68b-963f1f469cdc)

### Diagram Description

The entity-relationship diagram centers around Company as the root entity, ensuring shared-instance architecture with Users, Products, and DataSource all belonging to a specific company instance.

The operational core flows through Product, which maintains relationships with historical SalesTransactions that capture business activity over time. The DataSource entity manages the ingestion pipeline, creating ProcessedData that moves through Bronze-Silver-Gold transformation layers.

The predictive workflow shows ProcessedData feeding the generation of Predictions for specific Products. When predictions indicate critical conditions (low stock, excess inventory), the system creates Alerts that are delivered to relevant Users based on their roles and responsibilities.

This model displays a clear separation between operational data (Company, Product, Sales), data processing (DataSource, ProcessedData), predictive intelligence (Prediction), and user notifications (Alert, User), while supporting the core MVP functionality of demand forecasting and inventory optimization.

## 4.4 System Components Description

### System Architecture Overview

For this project, the system architecture is designed using a **layered architecture approach**. The solution is composed of a **frontend** and a **backend** that communicate through a **RESTful API**.

The backend is implemented as a modular system, where responsibilities are clearly separated into independent modules. These modules include:
- Data ingestion and processing
- Machine learning prediction engine
- Business logic layer (alerts, recommendations, and decision support)

This architectural approach improves **maintainability**, **scalability**, and **clarity** by isolating the machine learning components from the business rules and presentation layer.

### High Level Architecture

Before we start describing each layer components, it is important to clarify how the System context or High Level Architecture works:
```
┌─────────────────┐                          ┌─────────────────┐
│                 │      REST API            │                 │
│   Frontend      │ ──────────────────────>  │    Backend      │
│   (Web App)     │                          │   (FastAPI)     │
│                 │                          │                 │
└─────────────────┘                          └────────┬────────┘
                                                      │
                                                      │
                                                      ▼
                                             ┌─────────────────┐
                                             │                 │
                                             │    Database     │
                                             │   PostgreSQL    │
                                             │                 │
                                             └─────────────────┘
```

**Three Main Systems:** Frontend, Backend, and Database

### Frontend Components

#### Dashboard Component

Presents an aggregated view of demand predictions, inventory status, alerts, and key performance indicators. This component acts as the **main interaction point** for the user, orchestrating data provided by other frontend components.

**Technologies:**
- React
- HTML5 / CSS3

#### Visualization (Charts and Tables) Component

Responsible for visualizing historical sales data, inventory levels, and demand predictions using interactive charts and tables. This component helps users understand trends and patterns over time.

**Technologies:**
- React
- Charting libraries

#### Alerts and Recommendations Component

Displays system-generated alerts and recommendations related to stock shortages, overstock situations, and demand anomalies. Alerts are visually prioritized to support decision-making.

**Technologies:**
- React

#### API Client Component

Handles communication between the frontend and the backend through RESTful API calls. This component is responsible for fetching predictions, alerts, and historical data from the backend services.

**Technologies:**
- JavaScript / TypeScript
- HTTP client

> **Note:** These frontend components focus exclusively on presentation and user interaction, delegating all data processing, prediction logic, and business rules to the backend services.

### Database Components

#### Database Engine Component

Responsible for **persistent data storage** for the system. The database stores:
- Raw input data (inventory levels, historical sales, product identifiers/SKUs)
- Processed and aggregated datasets following a **Bronze, Silver, and Gold** data organization approach
- Results of demand predictions
- Generated alerts and recommendations produced by the backend services

Although all data resides within the same database engine, **logical separation** is maintained through schemas and tables to ensure data consistency and traceability across processing stages.

**Technologies:**
- PostgreSQL

> **For an MVP:** A single PostgreSQL database with logical separation provides simplicity, consistency, and easier maintenance, while still supporting future scalability.

### Backend Components

#### Data Ingestor / Integration Component

Responsible for handling the ingestion of raw data from external sources. This includes:
- Manual uploads of CSV or Excel files
- Future integration with the **Oceanic ERP system** through its API

The component validates incoming data, stores it as raw data in the database, and triggers the data pipeline for further processing.

**Technologies:**
- Python
- Pandas
- HTTP clients (OCEANIC ERP API)

#### Pipeline Component

Responsible for transforming raw input data into structured and aggregated datasets following the **Bronze, Silver, and Gold** data processing stages. This component ensures data quality, consistency, and proper feature preparation to be consumed by the machine learning model.

**Technologies:**
- Python
- Pandas

#### ML Demand Predictor Component

Machine learning engine responsible for consuming processed data from the pipeline and performing data splitting for training, validation, and testing purposes. This component generates **demand predictions** based on historical sales and inventory patterns.

**Technologies:**
- Python
- scikit-learn

#### Business Logic Component

Responsible for applying **business rules** on top of the machine learning predictions to generate alerts and recommendations. This component interprets prediction results and produces structured outputs that are later consumed and visualized by the frontend layer.

**Technologies:**
- Python

#### API Component

Component responsible for exposing backend functionality through **RESTful APIs**. It allows the frontend to retrieve:
- Predictions
- Alerts
- Recommendations
- Historical data generated by the backend services

**Technologies:**
- Python
- FastAPI

#### Persistence Component

Responsible for managing data persistence and interaction with the SQL database. This component handles data storage and retrieval for:
- Raw data
- Processed datasets
- Prediction results
- Alerts and recommendations generated by the backend

**Technologies:**
- Python
- SQLAlchemy
- PostgreSQL

### Summary

This architecture provides a clean separation of concerns across three main layers:

1. **Frontend Layer** - User interface and interaction
2. **Backend Layer** - Business logic, ML predictions, and data processing
3. **Database Layer** - Persistent data storage

The modular design ensures that each component can be developed, tested, and scaled independently while maintaining clear communication channels through well-defined APIs.

## 4.5 System Component Diagram
<img width="1000" height="700" alt="Component pt 6" src="https://github.com/user-attachments/assets/060667a2-88d9-4924-ad7f-8b9160d274bd" />

### Justification of the proposed architecture

The proposed architecture is based on a clear separation of components and responsibilities, following a layered and loosely coupled component-based approach. This design is well suited for small and medium-sized enterprises (SMEs).

The architecture effectively supports the system’s functional requirements, including data ingestion, processing, prediction, and visualization, while also addressing the prioritized non-functional requirements. Performance is ensured through dedicated components for data ingestion, processing pipelines, and a separate machine learning engine, allowing efficient handling of large datasets and timely API responses. Scalability is supported by the modular structure, which enables independent scaling of the backend, machine learning, and frontend components as data volume and user demand grow. Availability and reliability are enhanced by the clear separation between services, allowing maintenance and batch processing without impacting the entire system. Security is enforced through a centralized API layer, controlled access to the database, and support for encrypted communication and role-based access control. Finally, usability is improved by a dedicated frontend layer that delivers responsive dashboards, visualizations, and alerts while keeping backend complexity hidden from the user.

# 5. Interface Design

## 5.1 Interactive Prototype
- [Uizard Prediction Model made by the client](https://app.uizard.io/p/aa1cb071)
- [Uizard prediction model made by us](https://app.uizard.io/p/6736759f)

## 5.2 Prototype Testing
**Test User**
- Juan Gomez

**Test Case 1 — Upload Data**
- Result: User completed task successfully. No confusion observed.

**Test Case 2 — View Predictions**
- Result: User understood charts easily.

**Test Case 3 — Export Report**
- Result: User suggested bigger export button.

**Final User Feedback**
- User accepted the design and found it intuitive.

# 6. Sprint Development

## 6.1 Repositories and Backlog

Here are the links for the repository's source code and the project backlog:
* [Github Repository](https://github.com/Bosnape/Oceanic-Demand-Forecast)
* [Project Backlog](https://github.com/users/Bosnape/projects/4/views/1)

## 6.2 Weekly Meetings

The weekly meetings with the Product Owner for this Sprint can be checked [here](https://github.com/Bosnape/Oceanic-Demand-Forecast/wiki/Weekly-meetings).


