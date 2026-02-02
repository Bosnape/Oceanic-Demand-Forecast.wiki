# 1. Project Overview

## 1.1 Problem Description and Proposed Software Solution

**Problem Description:** Colombian small and medium-sized enterprises (SMEs), or PYMEs in Spanish, generate substantial operational data through their ERP systems, yet they lack the tools to transform this information into strategic insights. Usually, the data remains underutilized, serving primarily for compliance and historical record-keeping rather than guiding future business decisions. This gap in predictive capability creates significant operational and financial challenges that directly impact profitability and sustainable growth.

Companies regularly face lost sales opportunities due to stockouts when customer demand exists, but products are unavailable. At the same time, they struggle with capital tied up in slow-moving inventory that occupies valuable warehouse space without generating returns. Without the ability to anticipate demand patterns, purchasing decisions tend to be reactive, resulting in rushed orders at higher costs or excess stock that eventually requires markdowns. Moreover, the absence of cash flow forecasting leaves SMEs exposed to liquidity pressures, unable to properly anticipate incoming revenue and upcoming obligations. This uncertainty limits their ability to plan investments, negotiate favorable payment terms, and maintain financial stability during market fluctuations.

**Software Solution:** The proposed MVP is a web-based analytics platform designed to convert historical operational data into actionable business intelligence using machine learning. The solution offers flexible data integration, where companies can upload files manually through CSV or Excel formats, or connect directly to their Oceanic ERP system via API for automated data synchronization.

The platform's predictive engine employs algorithms like Prophet to identify seasonal trends and XGBoost to analyze complex variable relationships, drawing on historical sales, inventory, and financial information. It delivers forecasts in three key areas: product demand by SKU, inventory optimization with recommended reorder points, and cash flow projections. Users can interact with these insights through an intuitive dashboard that presents clear visualizations, sends timely alerts about potential stockouts or overstock situations, and enables report generation for planning purposes. The system accommodates different user needs, from business owners seeking a strategic overview to inventory managers requiring detailed product-level guidance, ensuring that valuable predictions reach the right people in accessible formats.

## 1.2 Project Team and Roles

| Name | Institutional Email | Photo | Role |
|------|---------------------|-------|------|
| Pablo Cabrejos | pcabrejosm@eafit.edu.co | ... | Scrum Master |
| Maria Alejandra Ortiz | maortizc2@eafit.edu.co | ... | Backend Developer |
| Martin Vanegas | mvanegaso1@eafit.edu.co | ... | Frontend Developer |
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

As for hardware systems, the MVP is meant to interact with:

* **Web browsers:** Desktop and mobile devices for platform access across different work environments
* **ERP servers:** Host operational data and provide connectivity through API endpoints that enable automated data synchronization
* **Cloud computing instances:** Handle computationally intensive tasks of machine learning model training and prediction generation, scaling resources dynamically based on processing demands

## 1.4 User Interaction Process
Description of how each user type interacts with the system.
*(Textual description or flow diagram)*

## 1.5 Glossary of Terms
Definitions of domain-specific terms and concepts.

# 2. Requirements Analysis

## 2.1 Functional Requirements
List and description of the main functional requirements identified through requirements elicitation.

## 2.2 Requirements Elicitation Process
Description of the elicitation techniques used, participants involved, execution dates, and supporting evidence.

## 2.3 Competitive Analysis
Analysis of at least three similar applications, including:
- Provider company
- Cost model
- Key differentiating factors of the proposed solution

# 3. User Story Mapping and Product Backlog

## 3.1 User Story Mapping
Description of the story mapping process and reference to the visual artifact (e.g., Miro, Canva).

## 3.2 Product Backlog
Link to the product backlog in the project management tool.
- Minimum of 20 user stories
- Grouped into at least 3 epics

## 3.3 Sprint 1 Planning
Description of the user stories selected for Sprint 1, including:
- Task breakdown
- Acceptance criteria
- Effort estimation
- Assigned responsible

# 4. Architecture Design

## 4.1 MVP Scope
Definition of the MVP scope relative to the complete proposed solution.

## 4.2 System Dimensions and Non-Functional Requirements
Description of:
- Expected response times
- Number of users
- Request volume
- Security, usability, accessibility, and other non-functional requirements

## 4.3 Domain Modeling
Description of the main business domain entities and their relationships.
*(Class diagram, ER diagram, or bounded context diagram recommended)*

## 4.4 System Components Description
Description of system components and subsystems, including selected technologies.

## 4.5 System Architecture Diagram
Architecture diagram and justification of the proposed design.

# 5. Interface Design

## 5.1 Interactive Prototype
Link to the interactive prototype or interface mockups.

## 5.2 Prototype Testing
Description of initial test cases, user feedback, and design validation.

# 6. Sprint Development

## 6.1 Repositories and Backlog

Here are the links for the repository's source code and the project backlog:
* [Github Repository]()
* [Project Backlog]()

## 6.2 Weekly Meetings

The weekly meetings with the Product Owner for this Sprint can be checked [here]().


