# 1. Project Overview

## 1.1 Problem Description and Proposed Software Solution

**Problem Description:** Colombian small and medium-sized enterprises (SMEs), or PYMEs in Spanish, generate substantial operational data through their ERP systems, yet they lack the tools to transform this information into strategic insights. Usually, the data remains underutilized, serving primarily for compliance and historical record-keeping rather than guiding future business decisions. This gap in predictive capability creates significant operational and financial challenges that directly impact profitability and sustainable growth.

Companies regularly face lost sales opportunities due to stockouts when customer demand exists, but products are unavailable. At the same time, they struggle with capital tied up in slow-moving inventory that occupies valuable warehouse space without generating returns. Without the ability to anticipate demand patterns, purchasing decisions tend to be reactive, resulting in rushed orders at higher costs or excess stock that eventually requires markdowns. Moreover, the absence of cash flow forecasting leaves SMEs exposed to liquidity pressures, unable to properly anticipate incoming revenue and upcoming obligations. This uncertainty limits their ability to plan investments, negotiate favorable payment terms, and maintain financial stability during market fluctuations.

**Software Solution:** The proposed solution is a web-based analytics platform designed to convert historical operational data into actionable business intelligence using machine learning. The solution offers flexible data integration, where companies can upload files manually through CSV or Excel formats, or connect directly to their Oceanic ERP system via API for automated data synchronization.

The platform's predictive engine employs algorithms like Prophet to identify seasonal trends and XGBoost to analyze complex variable relationships, drawing on historical sales, inventory, and financial information. It delivers forecasts in three key areas: product demand by SKU, inventory optimization with recommended reorder points, and cash flow projections. Users can interact with these insights through an intuitive dashboard that presents clear visualizations, sends timely alerts about potential stockouts or overstock situations, and enables report generation for planning purposes. The system accommodates different user needs, from business owners seeking a strategic overview to inventory managers requiring detailed product-level guidance, ensuring that valuable predictions reach the right people in accessible formats.

## 1.2 Project Team and Roles

| Name | Institutional Email | Photo | Role |
|------|---------------------|-------|------|
| Pablo Cabrejos | pcabrejosm@eafit.edu.co | ... | Scrum Master |
| Maria Alejandra Ortiz | maortizc2@eafit.edu.co | ... | Frontend Developer |
| Martin Vanegas | mvanegaso1@eafit.edu.co | ... | Backend Developer |
| Valentina Zapata | vzapatag5@eafit.edu.co | ... | UX Designer |
| Juan Felipe Florez | jfflorezg@eafit.edu.co | ... | Tester/QA |

## 1.3 Target Audience and System Context

The platform is designed to serve multiple stakeholders within SME organizations, each with distinct needs and perspectives on business intelligence. The primary user groups consist of:

* **Business Owners/General Managers (SMEs):** These are the primary decision-makers responsible for overall business strategy and planning within small and medium-sized enterprises. They need clear, actionable insights that drive strategic choices without requiring deep technical expertise to interpret. Their main concerns center on profitability, identifying growth opportunities, and maintaining healthy cash flow that sustains operations and enables expansion.

* **Inventory Managers:** Inventory managers oversee stock optimization and make critical reorder decisions that balance supply with demand. They require timely visibility into current inventory levels alongside reliable forecasts of future demand patterns. Their primary objective is preventing stockouts that result in lost sales while simultaneously avoiding excess inventory that ties up valuable working capital and warehouse space.

* **Financial Controllers:** These professionals manage cash flow monitoring and lead financial planning efforts within the organization. They need reliable projections for budget allocation and working capital management to ensure the business operates efficiently. Their focus centers on maintaining adequate liquidity to meet obligations while optimizing the use of financial resources for growth initiatives.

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

**Financial Controller:** Financial controllers navigate to the cash flow prediction dashboard, where they review projected income versus expenses for upcoming periods. The platform displays payment history patterns and uses this information to generate predictions about future cash movements. They can identify potential cash flow gaps well in advance, allowing them to take proactive measures such as adjusting payment terms with suppliers or arranging credit lines. These predictions inform financial planning decisions and help optimize working capital allocation across different business needs. When required for board presentations or banking relationships, they export detailed financial forecasts that demonstrate the company's anticipated financial position.

**Data Analyst/Operations Manager:** Data analysts manage the data ingestion process by either uploading historical data through CSV or Excel files or configuring the API connection to the Oceanic ERP system for automated synchronization. They map data fields from their company's systems to the platform's required schema and validate data quality by checking for missing values, inconsistencies, or anomalies. They monitor the ETL pipeline execution and review model performance metrics such as prediction accuracy and error margins to ensure reliable insights. They configure business rules and thresholds specific to their company's operations, including custom alert triggers and automated data refresh schedules. When issues arise, they serve as the main point of contact with the platform's support team to resolve technical concerns.

## 1.5 Glossary of Terms
Definitions of domain-specific terms and concepts.

# 2. Requirements Analysis

## 2.1 Functional Requirements
* **FR-01**: THE SYSTEM SHALL BE ABLE TO IMPORT FROM user-provided CSV and Excel files ALL THE historical sales and inventory data.
* **FR-02**: THE SYSTEM SHALL BE ABLE TO IMPORT FROM the ERP Oceanic system ALL THE sales, inventory, and financial data.
* **FR-03**: AFTER data ingestion THE SYSTEM SHALL PROCESS the imported data BY cleaning, validating, and normalizing ALL THE records.
* **FR-04**: AS SOON AS new data is ingested THE SYSTEM SHALL EXECUTE the data processing pipeline.
* **FR-05**: AFTER data preprocessing THE SYSTEM SHALL TRAIN a predictive machine learning model USING historical data.
* **FR-06**: AFTER model training THE SYSTEM SHALL EXECUTE the predictive model.
* **FR-07**: AFTER model execution THE SYSTEM SHALL GENERATE demand forecasts FOR each product SKU.
* **FR-08**: AFTER demand forecast generation THE SYSTEM SHALL DETECT potential stockout risks.
* **FR-09**: IF a stockout risk is detected THE SYSTEM SHALL TRIGGER an alert.
* **FR-10**: AFTER an alert is triggered THE SYSTEM SHALL DELIVER the alert notification TO the user.
* **FR-11**: WHILE the user is accessing the dashboard THE SYSTEM SHALL DISPLAY forecasts, inventory levels, and alerts.
* **FR-12**: AS SOON AS forecasts are updated THE SYSTEM SHALL REFRESH dashboard visualizations.
* **FR-13**: WHILE analyzing results THE SYSTEM SHALL DISPLAY a comparison BETWEEN historical and predicted data.
* **FR-14**: IF new historical data is available THE SYSTEM SHALL RETRAIN the predictive model.
* **FR-15**: WHILE the system is in operation THE SYSTEM SHALL MONITOR prediction accuracy
* **FR-16**: AFTER data processing THE SYSTEM SHALL CLASSIFY data INTO bronze, silver, and gold layers
* **FR-17**: WHILE data is stored THE SYSTEM SHALL MANAGE the data lifecycle.
* **FR-18**: AFTER data ingestion THE SYSTEM SHALL DETECT invalid or inconsistent records.
* **FR-19**: AFTER forecast generation THE SYSTEM SHALL STORE generated forecasts.
* **FR-20**: WHILE the system is operating THE SYSTEM SHALL LOG critical processing events.

## 2.2 Requirements Elicitation Process

To identify the system’s functional requirements, several elicitation techniques were applied in order to understand the business context, user needs, and the expected behavior of the system.

**Elicitation Techniques Used**

**Interview with the Product Owner**

A semi-structured interview was conducted with the Product Owner to identify the main business problems related to sales and inventory management. During the interview, needs such as lack of visibility into future demand, risk of stock shortages, excess inventory of low-rotation products, and the need for automated alerts to support decision-making were identified.

**Prototyping**

Prototypes were used to visually represent the main system functionalities, such as the prediction dashboard and alert notifications. Prototyping enabled early validation to ensure that the information presented by the system would be clear and useful for the end user.

**Participants Involved**

* **Product Owner**

* **Development Team**

**Execution Dates**

The requirements elicitation activities were carried out during the initial phase of the project, prior to defining the MVP scope.

**Supporting Evidence**

As evidence of the requirements elicitation process, the following artifacts are provided:

* **Screenshots of the system prototypes**

* **Summaries of the interview conducted**

**Relationship with Functional Requirements**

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
Link to the product backlog in the project management tool.
- Minimum of 20 user stories
- Grouped into at least 3 epics

## 3.3 Sprint 1 Planning

| User Story | Task breakdown | Acceptance criteria | Effort estimation | Assigned responsible |
|-----------|---------------|---------------------|-------------------|----------------------|
| Login to system | - Implement authentication endpoint<br>- User credential validation<br>- Role-based access control | - Users can log in with valid credentials<br>- Invalid credentials are rejected<br>- User role is correctly identified | 5 SP | Backend Developer |
| Upload historical data | - CSV/Excel upload endpoint<br>- File type validation<br>- Temporary storage of raw data | - System accepts CSV and Excel files<br>- Upload errors are handled properly<br>- Raw data is received successfully | 8 SP | Backend Developer |
| Validate uploaded data | - Check required fields<br>- Detect missing or inconsistent values<br>- Generate validation report | - Invalid records are detected<br>- Validation errors are reported clearly<br>- Valid records are separated | 8 SP | Backend Developer |
| Store validated data | - Persist validated data in database<br>- Assign data to Bronze layer<br>- Ensure data integrity | - Validated data is stored correctly<br>- Data follows defined schema<br>- Storage process is logged | 5 SP | Backend Developer |
| Run prediction model | - Prepare training dataset<br>- Execute prediction algorithm<br>- Generate forecast results | - Model executes without errors<br>- Forecasts are generated successfully<br>- Results are stored | 13 SP | Backend Developer |
| Generate monthly prediction | - Aggregate data by month<br>- Generate monthly forecasts<br>- Store monthly predictions | - Monthly forecasts are generated<br>- Predictions align with time periods<br>- Results are retrievable | 8 SP | Backend Developer |
| View prediction charts | - Frontend chart components<br>- API integration<br>- Render forecast charts | - Charts display prediction data<br>- Charts update correctly<br>- Visualization is clear | 8 SP | Frontend Developer |
| View prediction tables | - Tabular view component<br>- API data binding<br>- Pagination / formatting | - Prediction tables display correct data<br>- Data is readable and structured<br>- Tables update with new predictions | 5 SP | Frontend Developer |

# 4. Architecture Design

## 4.1 MVP Scope

The MVP establishes the foundational predictive analytics platform that transforms SME operational data into actionable business intelligence. This initial version prioritizes core forecasting capabilities, seamless data integration, and intuitive user interfaces that deliver immediate value to business decision-makers. In this sense, the following areas comprise the core functionality of the MVP:

Data Integration and Management:
* CSV/Excel manual data upload with validation and error reporting
* API connection to Oceanic ERP for automated data synchronization
* ETL pipeline implementing Bronze-Silver-Gold data architecture
* Field mapping tool to match company data columns with platform requirements (for example, "ProductID" to "SKU")
	
Predictive Intelligence Engine:
* Demand forecasting algorithm for monthly sales predictions 
* Inventory optimization calculations, including reorder point recommendations
* Model training pipeline using historical sales and inventory data
* Prediction accuracy metrics and confidence intervals

User Interface and Insights Delivery:
* User authentication and role-based access control
* Interactive dashboard with sales forecasts and inventory projections visualizations
* Inventory alerts for potential stockouts and overstock situations
* Notification system for critical alerts

Quality Assurance and Testing:
* Unit testing to verify individual module functionality
* Integration testing to ensure data flows correctly from ERP through ETL to dashboard
* User Acceptance Testing (UAT) with real users to validate that insights support decision-making
	
Deployment and Infrastructure **(Possibility)**:
* Docker containerization for consistent deployment across environments
* Cloud server configuration (AWS/Azure/DigitalOcean)
* System monitoring and observability tools for tracking platform health

## 4.2 System Dimensions and Non-Functional Requirements

The platform must meet specific operational dimensions and quality attributes that ensure security, reliability, scalability, and user satisfaction. These non-functional requirements establish the foundation for a production-ready system capable of handling real-world business demands while maintaining performance and data integrity.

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

Security:
* HTTPS/TLS encryption for all data transmission
* Role-based access control (RBAC) with password authentication requiring minimum complexity
* Data encryption at rest for sensitive business information
* Compliance with Colombian data protection regulations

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
* **ProcessedData:** Analytics-ready data that has been validated, cleaned, and enriched through the ETL pipeline (Bronze-Silver-Gold layers). Feeds both the ML models and dashboard visualizations.
* **Prediction:** Forecasts generated by ML models for specific products and time periods. Includes predicted demand, confidence intervals, and reorder recommendations.
* **Alert:** System-generated notifications about critical situations like potential stockouts or excess inventory. Delivered to users based on configured thresholds and business rules.

<img width="1000" height="700" alt="Component pt 6" src="https://github.com/user-attachments/assets/0f4106f9-60aa-4d9a-a524-536628a2e7b2" />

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


