
***
## Introduction
The Project My team and I are describing in this Requirements and Design Document is essentially a very much needed software upgrade for the pre-existing Bank Account Management System that is used by IE university, Madrid. The Upgrade's main purpose is to Better facilitate processes related to the management of accounts in the IE Bank Corp. In order to keep up with the increasing demands of the arena, this upgrade is essential because it will improve customer-experience, which will allow better functionality with the increasing complexity of customer needs requires more efficient account management and enhanced data handling capabilities.

The system upgrade is necessary because the current version lacks key functionalities and best practices. Specifically, it:

* Does not support capturing the customer's country information.
* Contains an insufficient number of tests, failing to cover all HTTP methods.
* Lacks proper Branch protection measures, such as version control or security features.
* Does not include automated deployment processes.
* Is unable to deploy to multiple testing environments before production, limiting the ability to thoroughly test new features before release.


### General System Description

This software update is designed to enhance the existing system by providing additional functionality to facilitate more effective data handling and customer engagement. This update adds a field to store the "Country" of each bank account in order to give the system better support for international customers. It will leverage Azure Application and githhub Workflows for monitoring and testing. It will be published into a User Acceptance Testing (UAT) platform to validate quality before the final release.

Features and Capabilities:

* A home page that allows responsiveness within the root URL.
* Field where new accounts enter the country information and store it
* Enhancement of Data Validation & user interaction processes on account creation
* Adding a couple more functional tests to the backend with pytest, and adjusting the existing unit tests to adhere to the new country field.
* Adding branch protection to all the repositories to prevent direct pushes to the main branch.
* Deploying Backend, Frontend and Infra to multiple development and user-acceptance testing environments before deploying to production.

Objective: The prime objective of this software project is to make the system capable enough so that it can easily manage more account information and other related processes with overall enhancement in performance, monitoring and reliability. Here, with the addition of a UAT environment, furthermore, the whole application is being tested before rolling it out avoiding unexpected issues in the production.

Justification for Software Type: This is going to be a web application and since we are dealing with holding types as bank accounts. the project will make use of Flask and SQLAlchemy. These technologies are offering flexibility and scalability that is seamlessly integrated with cloud platforms like Azure which are required for the operational needs of system and future scalability.



<!-- TODO: Provide a Product Description.

- Describe why the software (or upgrade) is being developed,  
- List the most important features and capabilities,  
- What is the software project intended to accomplish (objectives) 

This section should also summarize the decision to develop software of a particular type. 
For some software types, certain sections are not applicable
 -->

### System Context
The banking application is designed to operate in both local and cloud environments. It will run on a client-server model, where the frontend is a Vue.js application, and the backend is a Flask API. The system requires a database to store user and account data. The frontend will communicate with the backend through RESTful APIs, managing user interactions like account creation, updates, and deletions.

* **Frontend**: The frontend is built with Vue.js, offering a dynamic, single-page application (SPA) experience. It provides users with forms and views to interact with their bank accounts, including creating, viewing, and editing account details. The frontend communicates with the backend via RESTful APIs and is deployed as a standalone service. Vue Router is used for navigation between different components, including an account management section and a homepage. Vue’s responsiveness ensures compatibility with multiple devices, such as desktops and mobile.

* **Backend**: The backend is a Flask application that handles business logic, data validation, and interaction with the database. Flask is used for routing, and SQLAlchemy ORM manages database interactions, supporting both SQLite for local development and PostgreSQL for production. The backend is responsible for managing all account-related operations, including adding new fields like country to account creation and ensuring data consistency. The backend also integrates CORS (Cross-Origin Resource Sharing) policies to allow communication between different origins (e.g., localhost:8080 for the frontend and localhost:5000 for the backend).

* **Database**: The database stores user and account details. For local development, SQLite is used for simplicity, while PostgreSQL is preferred in production environments due to its scalability and security features. The database schema is managed using SQLAlchemy, and the backend API exposes CRUD operations (Create, Read, Update, Delete) to interact with account data.

The system assumes a modest user base during initial deployment, typically targeting internal users, such as business analysts, for User Acceptance Testing (UAT). It is expected to handle regular API requests for bank account management and CRUD operations (Create, Read, Update, Delete).

The application will depend on tools like GitHub for Version control, Source control and deploying with Azure to house deployments. The system will need Flask-CORS enabled for cross-origin resource sharing, given that the frontend and backend run on different domains for local, development and UAT.

The app must comply with industry-standard security protocols, ensuring safe data transmission, authentication, and data integrity, especially when deployed in cloud-based production environments.

<!-- TODO: Describe the context where this software product will run. Does it require other software? Expected number of users? Any other context relevant for the document
 -->

### Assumptions
Several key assumptions are being made to ensure the success of the project after the software upgrade:

- **Stable Infrastructure**: It is assumed that the existing infrastructure at IE Bank Corp. will remain accessible and stable, allowing work to continue from previous systems. Any issues with the existing codebase, such as errors or poor design, could significantly slow development progress.

- **Package and Dependency Compatibility**: The third-party libraries, packages, and dependencies used in the project are assumed to be compatible and up to date. There will be no major compatibility issues that could disrupt development.

- **Availability of Resources**: It is expected that the bank will maintain the necessary Azure subscription to support cloud hosting, CI/CD pipelines, and monitoring services. Additionally, the bank is assumed to be willing to cover the costs associated with these resources.

- **Hardware and Software Availability**: Both local development environments and production infrastructure (including servers and databases) will be readily available to support the software's needs.

- **Technology Stack Stability**: The technologies utilized in this project, including Vue.js, Flask, and SQLAlchemy, are assumed to be well-supported and stable throughout the development lifecycle.

- **Personnel Availability**: There will be enough skilled developers, testers, and DevOps professionals available for the project's duration. It is also assumed that the team will have the necessary expertise to use the chosen technologies effectively.

- **External Services**: The assumption is made that Azure and other external services will provide high availability and seamless integration without any major disruptions.

- **Access to Testing Resources**: During User Acceptance Testing (UAT), business analysts and necessary personnel will have access to the testing environment to verify the new features before deployment to production.

- **Compliance with Regulations**: The application is assumed to be compliant with relevant regulations, such as GDPR, without requiring significant redesigns to handle user data securely.

These assumptions are essential for the project's success. Any changes to these assumptions could impact the development timeline, system design, or overall project outcomes.


<!-- TODO: Provide a list of assumptions that are made in the design of the software.

Assumptions are statements about future situations, beyond the control of the project, 
whose outcome influence the success of a project. Identify basic assumptions upon which 
the specific software requirements depend such that if the assumptions change, the 
requirements also change.

Assumptions include:  
- Availability of a hardware / software platform  
- Developments in technology  
- Availability of personnel 
- Availability of specific equipment
 -->

### Constraints
The development of the banking application is subject to various constraints that limit design flexibility and dictate certain decisions.

- **Standards and Technologies**: The project is constrained to using specific technologies, including Vue.js for the frontend, Flask for the backend, and SQLAlchemy for ORM. These technologies must comply with modern web standards and ensure compatibility across different environments (local and cloud-based).

- **Security Requirements**: As the system manages sensitive banking data, strict security protocols like HTTPS, encryption, and access control must be in place. Compliance with data privacy regulations, such as GDPR, is mandatory, especially in the production environment.

- **Deployment and CI/CD**: The application must integrate with Azure for deployment and GitHub for source control and CI/CD. Azure Application Insights is required for monitoring performance and error tracking in the production environment.

- **Schedule**: The development and testing timelines are strict, and the software must be ready for User Acceptance Testing (UAT) before the final deployment to production. Delays could impact overall delivery.

- **Budgetary Constraints**: Using cloud infrastructure (Azure services) incurs costs, and the budget must be managed carefully. Any cost overruns could affect resource availability for development, testing, or deployment.

- **Policy and Regulation Compliance**: The application must adhere to financial industry regulations, including secure data storage, handling of personally identifiable information (PII), and auditability for financial transactions.

- **Potential Risks**: Dependency on external services such as Azure and third-party libraries like Vue.js introduces risks of outages or changes in service terms that could impact system uptime or require architectural adjustments.

- **Project Technologies**: The front-end of the application uses Vue.js, while the back-end is developed with Flask. The test environment uses SQLite as the database, but PostgreSQL is the chosen database for production.

- **Version Control**: Git is required for version control, and GitHub is used for code storage. GitHub Actions are employed to deploy the project across the development and UAT environments.

- **Hardware Resources**: The hardware allocated for the development and UAT environments includes:
  - Azure PostgreSQL Flexible Server: Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max IOPS)
  - Azure App Service Plan for Linux: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory)

- **Cost Sensitivity**: The project must be budget-friendly, minimizing costs to the bank. The budget may influence the amount of infrastructure resources available.

- **Completion Date**: The project must be completed by October 14, 2024.

- **Regulatory Compliance**: The system must comply with banking industry standards and regulations, including GDPR for data privacy.

These constraints define the parameters within which the project will be developed, ensuring it adheres to budget, security, and compliance requirements.

<!-- TODO: Provide a list of constraints that are imposed on the design of the software.

Constraints are conditions outside the control of the project that limit the design 
alternatives. Describe any high level items that limit the developer's options for designing 
the software such as: 
- Standards (including hardware and software) Imposed on the Solution  
- Schedule  
- Budget  
- Preferred Software Programming Language(s)  
- Required Development Tools  
- Handling of Security Requirements (if any)  
- Potential Risks 
- Policy and Regulation
 -->

## Software Requirements
***

### Functional requirements

<!-- TODO: describe 20 functional requirements. These requirements should describe high-level business functions performed by the system. Each requirement should be uniquely numbered and identified for traceability.  
- Describe engineering algorithms and business rules to be used in general terms  
- Describe sources of inputs (manual data entry, read files, etc.) 
- Describe the range of validity of input and validation  
- Describe any processing requirements: such as validity checks, sequence of operations, error handling, or responses to abnormal situations and degraded operations  
- Describe the outputs required: such as report formats, plotting, etc. 
- Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.
-->
#### Requirements Traceability Matrix

| **Requirement ID** | **Description**                                         | **Inputs**                                                | **Validation**                                  | **Outputs**                                             | **Test Case ID** |
|--------------------|---------------------------------------------------------|-----------------------------------------------------------|-------------------------------------------------|----------------------------------------------------------|-------------------|
| FR-01              | Home page provides links to key sections of the app.    | User request to load the homepage.                         | Page loads with functional links to other pages.| Homepage displays with all links visible.                  | TC-01             |
| FR-02              | Users can create accounts with name, currency, country. | Name, Currency, Country (new field).                       | All fields must be filled and valid.            | New account created and stored in the database.            | TC-02             |
| FR-03              | Retrieve details of specific account using unique ID.   | Account ID                                                 | Valid account ID.                              | JSON response with account details.                       | TC-03             |
| FR-04              | Display supported currencies for each account.          | Account ID                                                 | Valid account data.                             | List of supported currencies shown on the page.            | TC-04             |
| FR-05              | Check the current balance of an account.                | Account ID                                                 | Valid account ID.                              | Current account balance displayed.                        | TC-05             |
| FR-06              | Show status (active/inactive) of each account.          | Account ID                                                 | Valid account data.                             | Account status shown on the webpage.                       | TC-06             |
| FR-07              | Update account name for an existing account.            | Account ID, New Account Name                               | All fields are valid and ID exists.            | Account name updated and reflected on the frontend.        | TC-07             |
| FR-08              | Delete an account by its unique ID.                     | Account ID                                                 | Valid account ID.                              | Account deleted and removed from the database.             | TC-08             |
| FR-09              | Newly created/edited accounts appear on frontend.       | New account data                                           | Changes are properly applied.                  | Webpage instantly reflects newly created or edited accounts. | TC-09             |
| FR-10              | Backend returns account list in JSON format via API.    | API GET request                                            | Valid API request.                             | JSON response with list of all accounts.                   | TC-10             |
| FR-11              | Database stores and retrieves account details.          | Account data                                               | Valid account data stored in DB.               | Account details securely stored and retrievable.            | TC-11             |
| FR-12              | Backend unit tests using `pytest`                       | Unit test inputs                                           | Tests pass with expected results.              | Tests successfully validate backend functionality.          | TC-12             |
| FR-13              | API routes undergo functional testing.                  | API requests for each route                                | API responds with expected data.               | Tests ensure all API routes function as intended.           | TC-13             |
| FR-14              | Backend must pass automated tests before deployment.    | Backend code                                               | Tests pass successfully before deployment.     | Backend deployed only after successful tests.               | TC-14             |
| FR-15              | Frontend build and test before deployment.              | Frontend code                                              | Tests pass and frontend builds correctly.      | Frontend deployed only after successful build.              | TC-15             |
| FR-16              | Automatically provision resources in Azure.             | Infrastructure as Code (IaC) files                         | Correct execution of Azure provisioning scripts.| Resources are provisioned automatically in Azure.          | TC-16             |
| FR-17              | Auto deployment to development environment.             | Code commit to any branch                                  | CI/CD pipeline triggers deployment.            | App deployed to development environment.                    | TC-17             |
| FR-18              | Auto deployment to UAT on pull request to main.         | Pull request to main branch                                | Pull request triggers CI/CD pipeline.          | App deployed to UAT environment.                           | TC-18             |
| FR-19              | Main branch requires pull requests for changes.         | Change request to main branch                              | Pull request required for all main branch changes. | Only authorized changes made to main branch.                | TC-19             |
| FR-20              | Real-time data handling between frontend and backend.   | Account data                                               | Data updates handled correctly between FE and BE. | Data updates appear in real-time on both frontend and backend. | TC-20             |




### Non-functional requirements

#### Security
<!-- TODO: describe 5 non-functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
-->

- **NFR-01: Web Security Features**
  - **Description**: Web Application Firewall (WAF) and Azure AD authentication must be implemented to protect the application from common web vulnerabilities.
    - **Development**: WAF should protect against basic threats in development.
    - **Testing/UAT**: Both WAF and AD authentication should be enabled to secure the environment.
    - **Production**: WAF and AD authentication must be strictly enforced to ensure secure access.

- **NFR-02: HTTPS Enforcement**
  - **Description**: HTTPS and SSL certificates must be enforced for secure communication between the frontend and backend.
    - **Development**: HTTPS must be enabled for local environments.
    - **Testing/UAT**: Full SSL enforcement with testing certificates.
    - **Production**: Certificates from trusted authorities must secure communications.

- **NFR-03: Authentication**
  - **Description**: Azure Active Directory (AAD) must be integrated to manage user authentication and role-based access across environments.
    - **Development**: Implement basic AD integration for testing purposes.
    - **Testing/UAT**: Full AD-based role management must be used to restrict access.
    - **Production**: Strict AD controls for authentication and permissions must be enforced.

- **NFR-04: Secure Environment Variables**
  - **Description**: Sensitive data such as database credentials must be securely stored using Azure Environment Variables.
    - **Development**: Store local environment secrets securely in .env files.
    - **Testing/UAT**: Ensure secrets are managed via environment variables.
    - **Production**: All sensitive data must be stored in Azure Key Vault and accessed via secure environment variables.

- **NFR-05: Database Security**
  - **Description**: Firewall rules must be set for the Azure Database for PostgreSQL to allow access only from specific IPs.
    - **Development**: Restrict database access to developer machines only.
    - **Testing/UAT**: Restrict access to staging environments and team IP addresses.
    - **Production**: Strict firewall rules to allow access only from the production app and trusted IPs.

#### Availability and Reliability
<!-- TODO: describe 5 non functional requirements for system availability, which is the time when the application must be available for use and times that are most acceptable for maintenance; and for system reliability, which is the probability that the system will operate without failure over a specified time period. Reliability aims to minimize system failures and downtime, while availability aims to maximize operational time.

Reference links:
- Service Level Agreements (SLA) for Azure Services: https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1
- Product availability: https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/
- Azure reliability documentation: https://learn.microsoft.com/en-us/azure/reliability/overview
- Reliability guides by service: https://learn.microsoft.com/en-us/azure/reliability/overview-reliability-guidance
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server

-->

- **NFR-06: System Uptime**
  - **Description**: The system must maintain an availability rate of 99.95% to ensure minimal downtime during peak operation.
    - **Azure App Service**: Must be deployed with automatic scaling enabled and utilize multiple Availability Zones for failover support.
    - **Azure Database for PostgreSQL**: Configure with automatic failover and backup replication across Availability Zones.
    - **Maintenance Window**: Regular maintenance should occur during non-peak hours, preferably between 2 AM and 5 AM.

- **NFR-07: Auto-scaling Capabilities**
  - **Description**: Auto-scaling should be configured to ensure that the system can handle traffic surges without manual intervention.
    - **Azure App Service**: Must support dynamic scaling to handle increased load without performance degradation.
    - **Azure Database for PostgreSQL**: Enable automatic scaling to manage database performance during high-traffic periods.
    - **Load Balancing**: Use load balancers to distribute requests across instances to prevent overloads.

- **NFR-08: Continuous Monitoring**
  - **Description**: Monitoring must be enabled to track system health and send alerts in case of any issues.
    - **Azure Monitor**: Configure to track application performance metrics and availability.
    - **Azure Application Insights**: Set up alerts for downtime, performance degradation, or unexpected failures in services.
    - **Response Time**: Alerts must be reviewed and addressed within 30 minutes to ensure rapid response to issues.

- **NFR-09: Load Testing**
  - **Description**: The system should undergo regular load testing to ensure it can manage peak usage efficiently.
    - **Azure Load Testing**: Conduct simulations for expected peak traffic conditions to evaluate system performance.
    - **Stress Tests**: Perform stress tests to determine the system's breaking points and how it handles recovery.
    - **Testing Schedule**: Load testing should be conducted at least quarterly, especially after major updates.

- **NFR-10: Disaster Recovery**
  - **Description**: The system must have a disaster recovery plan in place to ensure recovery in case of system failure.
    - **Azure Backup**: Ensure regular backups of all critical components, including databases, to enable restoration.
    - **Azure Site Recovery**: Enable site recovery services to minimize downtime during a failure or disaster.
    - **Recovery Time Objective (RTO)**: The system must be restored to operational status within 2 hours of any catastrophic failure.


#### Recoverability
<!-- TODO: describe 5 non functional requirements for system recoverability, which is the ability to restore the system to a specified operational level after a disaster or other failure. Recoverability aims to minimize the time and data lost during a system failure.

Reference links:
- Disaster recovery overview: https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server
-->
- **NFR-011: Backup and Restore**
  - Description: The system should enable point-in-time restore for Azure Database for PostgreSQL, allowing recovery from accidental data deletion or corruption.
    - Azure Database for PostgreSQL: Must support point-in-time recovery to restore the database to a previous state.
    - Recovery Time Objective (RTO): Restore the database within 1 hour of failure.
    - Regular Backups: Daily automated backups to ensure minimal data loss.

- **NFR-012: Infrastructure Automation**
  - Description: Azure infrastructure resources must be fully deployable and recoverable using Infrastructure as Code (IaC) tools such as ARM templates or Terraform.
    - ARM Templates: Ensure full automation of Azure resource creation and recovery.
    - IaC Version Control: Store templates in GitHub for versioning and auditing.
    - Rapid Recovery: Full infrastructure rebuild should not exceed 2 hours.

- **NFR-013: Automated Resource Provisioning**
  - Description: GitHub Actions should be used to automate provisioning and recovery of all resources during disaster recovery efforts.
    - GitHub Workflows: Automate deployment and provisioning using pre-configured workflows.
    - Continuous Integration: Trigger builds and recovery scripts automatically based on failures or alerts.
    - Minimal Manual Intervention: All critical resources should be provisioned without manual configuration.

- **NFR-014: Rebuild Capability**
  - Description: Azure App Services should be able to be quickly rebuilt in case of unexpected failure or data corruption.
    - Rebuild Time: Services should be capable of being rebuilt in under 1 hour.
    - App Service Backup: Use automated backups to recover the latest application state.
    - Service Monitoring: Continuous monitoring must alert the team in case a rebuild is necessary.

- **NFR-015: Deployment Slots for Rollbacks**
  - Description: Azure App Service deployment slots must be utilized to allow quick rollbacks if a new deployment introduces issues.
    - Staging Slot: Create a staging slot for testing changes before promoting to production.
    - Rollback Time: Rollbacks should occur within 10 minutes of detecting an issue.
    - Testing Procedures: Ensure proper testing in deployment slots to minimize rollback occurrences.


#### Business Continuity
<!-- TODO: describe 5 non functional requirements for business continuity, which is the ability of an organization to maintain essential functions during, as well as after, a disaster has occurred. Business continuity aims to minimize the impact of a disaster on the organization.

Reference links:
- Business Continuity Management Program: https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program
-->

- **NFR-016: Recovery Time Objective (RTO)**
  - Description: Define and implement recovery time objectives to restore critical services and minimize downtime after system disruptions.
    - RTO Target: Ensure that critical services are restored within 2 hours after any disruption.
    - Regular Audits: Conduct regular audits to verify compliance with RTO standards.
    - Testing: Perform scheduled recovery drills to validate RTO adherence.

- **NFR-017: Backup Policies**
  - Description: Implement robust backup policies to protect essential application data and ensure minimal data loss during system failures.
    - Daily Backups: Ensure daily backups for both application data and the database.
    - Retention Period: Maintain backups for at least 30 days for recovery purposes.
    - Encrypted Backups: All backups must be encrypted to ensure data security.

- **NFR-018: Redundant Infrastructure**
  - Description: Maintain redundant infrastructure components to ensure system availability even in the event of failure.
    - Redundant Database: Implement redundant PostgreSQL servers in different availability zones.
    - Load Balancing: Use Azure load balancing to distribute traffic between redundant servers.
    - Cross-region Redundancy: Enable cross-region redundancy for critical services.

- **NFR-019: Disaster Recovery Planning**
  - Description: Develop and implement comprehensive disaster recovery plans for critical services to minimize impact during outages.
    - Disaster Recovery Plan: Establish clear procedures for recovering from catastrophic system failures.
    - Data Recovery Drills: Perform bi-annual disaster recovery drills.
    - Contingency Plan: Prepare contingency plans for manual intervention if automation fails.

- **NFR-020: Automated Failover**
  - Description: Implement automated failover systems to handle hardware failures and ensure continuity of service.
    - Failover Systems: Configure Azure services with automated failover capabilities for both App Services and PostgreSQL.
    - Failover Timeframe: Ensure failover completion within 5 minutes of system failure detection.
    - Health Monitoring: Use continuous health checks to trigger failover when required.


### Cost management

<!-- TODO: describe 5 non functional requirements for cost management, which is the process of planning and controlling the budget of a project or business. Cost management aims to minimize the cost of the project or business.

Reference links:
- Gets started: Manage cloud costs: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs
- Azure App Service: https://azure.microsoft.com/en-us/pricing/details/app-service/linux
- PostgreSQL: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
-->
In our Project, we will incur the following costs:

| Resource                                   | Specification                                           | Estimated Monthly Cost (per environment)   | Notes                                                                      |
|--------------------------------------------|---------------------------------------------------------|--------------------------------------------|----------------------------------------------------------------------------|
| **Azure PostgreSQL Flexible Server**        | Burstable, Standard_B1ms | €30                                    | Can use Azure Reserved Instances |
| **Azure App Service Plan for Linux**        | Basic Service Plan, B1        | €13                                    | Use Azure Dev/Test pricing when in a dev or UAT Env |
| **Azure Application Insights**              | first 5 GB of data/month are Completely free for a certain period                       | €0(free)                                       | Assuming usage stays within "free" period.                                 |

---
_** Projected Monthly Costs:**_

- **Total Cost per Environment**: €30 (Azure PostgreSQL) + €13 (Azure App Service) + €0 (Application Insights) = **€43 per environment**.

---

_**Cost Savings Initiatives(NFR's)**_

The following are ways in which we can reduce this cost:

- NFR-21: **Resource Sizing**:  
  Appropriately size Azure services (e.g., using the B1 service plan) to control costs and meet performance needs.

- NFR-22: **Auto-scaling Configuration**:  
  Configure auto-scaling to reduce resource usage and costs during low-traffic periods by adjusting capacity automatically.

- NFR-23: **Cost Monitoring**:  
  Use Azure Cost Management tools to monitor expenses and set up alerts when exceeding predefined budget thresholds.

- NFR-24: **Optimized Storage**:  
  Use Azure PostgreSQL’s flexible server with right-sized storage based on the project’s actual data requirements.

- NFR-25: **Review and Optimize Resources**:  
  Regularly review Azure Advisor recommendations to remove idle instances and optimize resource usage.

---

_**Savings Calculation**_

By implementing the above cost-saving measures, we project the following reductions:

| Measure                       | Monthly Savings Potential (per environment) | Notes                                                |
|-------------------------------|---------------------------------------------|------------------------------------------------------|
| **Azure Reserved Instances**   | €10 (approx.)                               | 1-year or 3-year reserved instances for PostgreSQL    |
| **Auto-scaling & Optimization**| €5                                          | Reduced over-provisioning during low-traffic periods  |
| **Azure Dev/Test Pricing**     | €6                                          | Dev/UAT pricing for non-production environments       |

---

_**Total Projected Savings**_

- **Original Cost**: €43 per environment
- **Projected Savings**: €10 (Reserved Instances) + €5 (Auto-scaling) + €6 (Dev/Test Pricing) = **€21** 
- **New Monthly Cost per Environment**: €43 - €21 = **€22**

This represents a **48.8% reduction** in monthly costs per environment.


#### System Maintenance and Support

- **NFR-026: Monitoring and Alerting**
  - Description: Continuous monitoring of backend, frontend, and database systems is critical to detect and resolve issues promptly.
    - Azure Monitor: Configure Azure Monitor and Application Insights to log system metrics and error rates.
    - Alerts: Set up alerts to notify the support team when performance thresholds are breached or failures occur.
    - Response Time: Alerts must be responded to within 15 minutes.

- **NFR-027: Log Management**
  - Description: Proper log management is essential for troubleshooting and auditing.
    - Azure Log Analytics: All logs (application, database, and security) must be stored in Azure Log Analytics for detailed querying.
    - Log Retention: Logs should be retained for 90 days to support compliance and auditing requirements.
    - Proactive Review: Scheduled reviews of logs must be conducted bi-weekly to identify potential issues.

- **NFR-028: Automatic Patch Management**
  - Description: Ensure that all system components are up-to-date with the latest security patches.
    - Azure Patching: Enable automatic patching for Azure App Services and PostgreSQL.
    - Maintenance Windows: Schedule maintenance during non-peak hours to apply patches with minimal disruption (e.g., between 2 AM – 5 AM).
    - Zero Downtime: Ensure the application remains accessible during patching by using deployment slots or downtime scheduling.

- **NFR-029: Incident Response and Root Cause Analysis**
  - Description: A formal incident response process should be established to handle system failures.
    - Incident Reporting: Automatically trigger incident reports when Azure Monitor detects a critical failure.
    - Root Cause Analysis: Conduct root cause analysis (RCA) within 24 hours after an incident.
    - RCA Documentation: Reports must include the issue cause, resolution steps, and measures to prevent recurrence.

- **NFR-030: Continuous Support and Documentation**
  - Description: The system must be actively supported by development and operations teams with robust documentation.
    - Knowledge Base: Maintain a knowledge base with runbooks, troubleshooting steps, and architectural documentation.
    - 24/7 Support: Ensure 24/7 availability of support personnel to address critical issues.
    - Documentation Update: Update documentation quarterly to reflect system changes and new features.


## Software modelling

### Use Case and Sequential model

![diagram-export-10-15-2024-10_52_53-PM](https://github.com/user-attachments/assets/2deebf32-7c0e-4691-a630-41850dfbabd8)


| **Use Case Name** | Create Banking Account | View Banking Account | Delete Banking Account | Edit Banking Account |
| --- | ---- | ---- | ---- | ---- |
| **Summary** | A user creates a new account by entering details(Name, Currency type and Country). | A user views the details of an existing account. | A user deletes an existing account. | A user edits the details of an existing account(Name, Currency type and Country). |
| **Basic Flow** | 1. User clicks "Create Account".<br>2. System prompts for details (Name, Currency, Country).<br>3. User enters the information.<br>4. System validates and stores the account. | 1. User requests to view an account.<br>2. System displays account list.<br>3. User selects an account.<br>4. System shows account details. | 1. User selects the account to delete.<br>2. System prompts for confirmation.<br>3. User confirms.<br>4. System deletes the account. | 1. User selects the account to edit.<br>2. System displays current account info.<br>3. User edits account details.<br>4. System saves the changes. |
| **Alternative Flows** | 1. If required fields are missing, the system will prompt the user again.<br>2. If validation fails, the account is not created. | If the account is not found, an error is displayed. | If the user cancels the action, the account is not deleted. | If validation fails, changes are not saved, and an error is shown. |
| **Extension Points** | Validation errors, database failures. | Network error during retrieval. | Confirmation step for deletion. | Validation checks before submission. |
| **Preconditions** | User is logged in. | User has created accounts. | User has created accounts. | User has created accounts. |
| **Postconditions** | New account is added to the system. | Account details are displayed to the user. | The account is removed from the system. | Updated account details are stored in the system. |
| **Business Rules** | The account must be created with valid data. | Only existing accounts can be viewed. | Only the owner can delete their account. | Only valid data can be entered for updates. |

<!-- TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (), street, city, state, zipcode(), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

-->

### Entity relationship diagram
<img width="575" alt="Screenshot 2024-10-15 at 18 04 01" src="https://github.com/user-attachments/assets/01d89bbf-f79c-4b82-aabe-543ea1098267">


<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->

### Data flow diagram
![diagram-export-10-15-2024-7_20_51-PM](https://github.com/user-attachments/assets/04f072f4-aea2-457a-adb2-c7f66b801c20)


<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->

## Design



### Infrastructure Architecture design
![diagram-export-10-15-2024-11_31_41-PM](https://github.com/user-attachments/assets/bde0fa1e-049f-40c3-b3c1-517ba8186f88)

<!-- TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview
-->

### GUI mockups
<!-- TODO: Provide sketches of how the User Interface would be structured, along with any styling details(fonts, color palette, etc).
There should be a mockup for every different view in the application
-->
_**Home Page Mockup:**_

<img width="661" alt="Screenshot 2024-10-15 at 21 46 20" src="https://github.com/user-attachments/assets/d933a872-9128-4f7b-8188-4666bb76f118">

_**Accounts Page Mockup**_
- Font Used: **Helvetica Neue**
<img width="1215" alt="Screenshot 2024-10-15 at 22 22 07" src="https://github.com/user-attachments/assets/31e68e4f-4ccb-4a8d-99d5-2795956cba1c">


### FrontEnd Description
As previously mentioned, the frontend is built using **Vue.js** and relies heavily on **Vue Router** and **Axios** to handle navigation and API requests:

1. **Vue Components**: Each view of the application, such as the homepage, account creation, and account management, is handled by individual Vue components. For example:
   - `Homepage.vue`: Defines the structure of the home page and includes a button to navigate to the "Accounts" page.
   - `AppAccounts.vue`: Displays the list of accounts retrieved from the backend API. It makes GET requests to the backend using Axios and renders the data on the page.

2. **Routing**: 
   - **Vue Router** is used to define multiple routes within the app (`/`, `/accounts`, etc.). These routes map to Vue components such as `AppAccounts.vue`, enabling navigation between the home page and the accounts section.
   - The **router.js** file configures the paths and links Vue components to specific URLs (e.g., `/accounts` loads the `AppAccounts.vue` component).

3. **Axios Integration**: 
   - **Axios** is used to handle all HTTP requests. For example, when creating an account, a POST request is made to the `/accounts` API endpoint:
     ```js
     axios.post('/accounts', { name: this.name, currency: this.currency, country: this.country })
     ```
   - When viewing all accounts, a GET request is made to retrieve account data from the backend and display it in a list.

4. **Form Validation and Data Binding**:
   - Forms in components like `CreateAccount.vue` use two-way data binding with `v-model` to capture and bind input fields (name, currency, country) to the Vue instance data. This ensures data integrity before submission.

5. **Deployment Pipeline**:
   - The frontend is deployed using **GitHub Actions**. The pipeline includes steps for installing dependencies (`npm install`), building the Vue app (`npm run build`), and uploading the built app as an artifact to Azure App Service.

The Following is the UI curated from the program when it is deployed either locally or to Azure:
<img width="555" alt="Screenshot 2024-10-15 at 20 19 21" src="https://github.com/user-attachments/assets/2c6617fb-08da-42ec-b990-c11097e4e282">

<img width="1117" alt="Screenshot 2024-10-14 at 23 14 20" src="https://github.com/user-attachments/assets/2af662fc-c0d2-41ba-9d88-6aad7ada99ca">


### Backend Description
As mentioned, The backend is built with **Flask** and follows a RESTful design. Key components include:

1. **Routes (Endpoints)**:
   - The `routes.py` file defines the primary endpoints (`/accounts`, `/accounts/<id>`) that handle CRUD operations on accounts.
     - `POST /accounts`: Handles account creation by accepting user inputs (name, currency, country) and storing them in the database.
     - `GET /accounts`: Retrieves a list of all accounts from the database.
     - `GET /accounts/<id>`: Fetches details of a specific account based on its unique ID.

2. **Data Models**:
   - The `Account` model in `models.py` is defined using **SQLAlchemy**, which maps the account table in the PostgreSQL database. Each account has fields such as `name`, `account_number`, `balance`, `currency`, `country`, and `status`.
     ```python
     class Account(db.Model):
      id = db.Column(db.Integer, primary_key=True)
      name = db.Column(db.String(32), nullable=False)
      account_number = db.Column(db.String(20), nullable=False, unique=True)
      balance = db.Column(db.Float, nullable=False, default = 0.0)
      currency = db.Column(db.String(1), nullable=False, default="€")
      status = db.Column(db.String(10), nullable=False, default="Active")
      created_at = db.Column(db.DateTime, nullable=False, default=datetime.utcnow)
      country = db.Column(db.String(56), nullable=False)
     ```
   - SQLAlchemy automatically handles interactions between the Python objects and the database, such as querying for accounts and saving new accounts.

3. **Error Handling & Validation**:
   - The API includes input validation to ensure that all required fields are present (e.g., name, currency, and country). Errors are handled using standard HTTP status codes, with 400 for bad requests or 404 for not found.

4. **Testing (Explained more in depth below)**:
   - The backend uses **Pytest** for both unit and functional testing. Unit tests validate the business logic and database interactions, while functional tests ensure that the API routes behave as expected.

5. **CI/CD with GitHub Actions**:
   - The backend is integrated with a **CI/CD pipeline** that automatically builds and tests the backend on every push. The tests must pass before the code is deployed to either the development or UAT environments.
   - The pipeline runs automated tests (unit and functional) using **Pytest** and deploys the API to **Azure App Services** once the tests pass.

6. **Environment Configuration & Security**:
   - Environment variables, such as database credentials and API keys, are securely managed. These environment variables are passed at runtime, ensuring sensitive data is not hardcoded into the codebase.

Simple Homepage to Access the Database:

<img width="365" alt="Screenshot 2024-10-14 at 23 15 06" src="https://github.com/user-attachments/assets/ebd2274e-438d-4629-ac72-0aa24a55031b">

POSTGRESQL DATABASE:

<img width="424" alt="Screenshot 2024-10-14 at 23 15 38" src="https://github.com/user-attachments/assets/bf44e618-c88e-47bf-b57f-6211582eb25e">

## Github Set up
### Git Feature Workflow Strategy



The GitHub workflow follows a **feature-branch development strategy** tailored for continuous integration and deployment across multiple environments. 

In this strategy, the Development environment is configured to trigger deployments on any branch commit or through manual initiation. This ensures rapid iteration and continuous testing of feature branches.

For the UAT (User Acceptance Testing) environment, deployment is triggered either by opening a pull request to the main branch or through manual initiation as well. This approach ensures that changes undergo proper review and testing before merging into production, promoting a stable and well-tested workflow.

The GitHub flow supports the following key processes:

* **Development** happens on feature branches, where commits can trigger deployments for early-stage testing. 
Here We See a commit Causing a deployment from the Infrastructure Workflow, However, UAT is skipped as it was a commit that called it and not a PR on Manual Trigger:
<img width="691" alt="Screenshot 2024-10-15 at 15 46 38" src="https://github.com/user-attachments/assets/b7a1f837-2d14-46d6-ad22-c5a273f31173">
<img width="593" alt="Screenshot 2024-10-15 at 15 47 05" src="https://github.com/user-attachments/assets/1e7f6181-1923-4576-8616-3a145afa9339">


* **UAT** ensures that pull requests and merges to the main branch go through proper testing cycles and only deploy the software to the UAT environment. This is deeply important for ensuring proper functionality before merging a branch to main, as this must be done through a pull request that activates deployment, it also allows for deployment when merging all branches of our Backend, Frontend And Infra to main with the added changes of the Software Update, Ensuring automatic deployment when finalizing our application:
<img width="688" alt="Screenshot 2024-10-15 at 15 56 17" src="https://github.com/user-attachments/assets/5c24fd60-29b1-4ddb-b72f-e5f91b525c78">
<img width="600" alt="Screenshot 2024-10-15 at 15 56 44" src="https://github.com/user-attachments/assets/c36ca08b-0c66-4d26-9fbd-1131f043f57e">




* **Manual triggers** are integrated into the workflow, allowing flexibility for deploying or testing at any stage without needing to commit or open a pull request. This is an extremely important process throughout creation so that the syntax of the code can be evaluated and debugging can be performed before automating the deployment process. This Process will trigger both Dev and UAT, first when the UAT Workflow logic was not yet added to the yml of each Be, Fe and Infra, I just used it to test Dev, Later using it to test both Dev and UAT:
<img width="685" alt="Screenshot 2024-10-15 at 16 04 39" src="https://github.com/user-attachments/assets/7f183477-723f-4af3-b59b-758abd459600">
<img width="594" alt="Screenshot 2024-10-15 at 16 04 58" src="https://github.com/user-attachments/assets/133a4f0b-14dc-4df5-bf52-1e56118eab87">

This strategy enforces continuous integration practices while maintaining the necessary checks to promote code stability and quality.

### Environments design

<!-- TODO: Describe the environments the proposed system requires: local development environment, cloud  development environment and user acceptance test environment.

Describe the purpose of each environments and the components they are made of.
-->
### Environments Design

The proposed banking application requires three main environments for development, testing, and deployment: a **Local Development Environment**, a **Cloud Development Environment**, and a **User Acceptance Test (UAT) Environment**. Each environment serves a unique purpose in the overall lifecycle of the application, ensuring that the system can be developed, tested, and validated at various stages.

---

#### Local Development Environment
- **Purpose**: This environment is designed for developers to write, test, and debug code locally. It provides a controlled setting where changes can be made without affecting the live system or shared development instances.
- **Components**:
  - **Frontend**: Runs Vue.js locally using Node.js.
  - **Backend**: Flask is executed locally with SQLite as the database for easy setup.
  - **Testing Tools**: Local unit and functional testing is performed with `pytest`.
  - **Configuration**: Local .env for environment-specific settings. CORS enabled, allows frontend-backend communication on different local ports.

---

#### Cloud Development Environment
- **Purpose**: A shared environment for integration testing. This environment is hosted on Azure and used for deploying changes from any development branch to ensure all components (frontend, backend, and database) integrate well before moving to UAT.
- **Components**:
  - **Frontend**: Deployed on Azure App Service.
  - **Backend**: Hosted on Azure App Service, connected to an Azure PostgreSQL database.
  - **Database**: Uses Azure PostgreSQL Flexible Server for persistent storage.
  - **CI/CD**: Changes are automatically deployed to this environment using GitHub Actions, with Azure monitoring and logging enabled through Azure Application Insights.

---

#### User Acceptance Test (UAT) Environment
- **Purpose**: The UAT environment is used by business analysts and stakeholders to validate the system before it goes to production. It closely mimics the production environment to ensure that everything functions as expected under real-world conditions.
- **Components**:
  - **Frontend**: Deployed on Azure App Service with UAT-specific configurations.
  - **Backend**: Runs on Azure App Service and connects to a separate UAT Azure PostgreSQL database.
  - **Database**: A dedicated Azure PostgreSQL Flexible Server instance for UAT to keep the testing data isolated.
  - **CI/CD**: Pull requests to the main branch trigger automatic deployments to UAT via GitHub Actions.
  - **Monitoring & Logging**: Azure Application Insights monitors performance and logs errors for UAT.

---

#### Comparison Table

| **Feature**                | **Local Development**                            | **Cloud Development (DEV)**                      | **User Acceptance Test (UAT)**                         |
|----------------------------|--------------------------------------------------|--------------------------------------------------|-------------------------------------------------------|
| **Purpose**                 | Local code testing & debugging                   | Integration testing in the cloud                  | Final validation before production                    |
| **Frontend**                | Vue.js (Local Node.js Server)                    | Deployed to Azure App Service                     | Deployed to Azure App Service                         |
| **Backend**                 | Flask (Local Server with SQLite)                 | Flask on Azure App Service                        | Flask on Azure App Service                            |
| **Database**                | SQLite                                           | Azure PostgreSQL Flexible Server (DEV)            | Azure PostgreSQL Flexible Server (UAT)                |
| **Deployment**              | Manual (local execution)                         | Automatic via GitHub Actions (any branch)         | Automatic via GitHub Actions (main pull request)       |
| **Testing**                 | Local unit/functional tests (e.g., pytest)       | Cloud-based integration testing                   | User acceptance testing                               |
| **Monitoring & Logging**    | N/A                                              | Azure Application Insights                        | Azure Application Insights                            |
| **User Access**             | Developer only                                   | Developers and testers                            | Business analysts and stakeholders                    |

This structured approach ensures a smooth transition from local development to integration testing and, ultimately, to user validation in UAT, reducing risks and potential issues before production deployment.


### Release strategy

<!-- TODO: Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.
-->
### Release Strategy

Our release strategy revolves around structured Continuous Integration (CI) and Continuous Delivery (CD) pipelines, ensuring a smooth, automated process for deploying code and infrastructure across different environments: Local Development, Cloud Development, and User Acceptance Testing (UAT). The strategy is implemented using GitHub Actions, Azure, and Infrastructure as Code (IaC) principles.

---

#### 1. Development Environment Deployment
- **Trigger**: Code pushed to any branch starts the CI process.
- **CI Process**:
  - Run unit tests for both frontend (Vue.js) and backend (Flask) applications.
  - Lint code for quality and consistency.
  - Build frontend and package backend.
  - Deploy infrastructure components using Bicep templates.
  - Deploy the built Vue.js and Flask applications to the Cloud Development environment via Azure.
- **Purpose**: Enables rapid feedback and iteration by deploying the latest changes to a development environment where developers can test features in real-time.

---

#### 2. UAT Environment Deployment
- **Trigger**: A pull request to the main branch from the development branch initiates UAT deployment.
- **CD Process**:
  - Deploy the same infrastructure and application setup as in development using Azure Bicep templates.
  - Run integration tests to ensure end-to-end functionality.
  - Perform smoke tests to verify the core features of the application in the UAT environment.
- **Purpose**: This environment mimics production, allowing business analysts and testers to validate features before moving to production.

---

#### 3. Infrastructure as Code (IaC) Automation
- **Deployment Configuration**:
  - All infrastructure components, including Azure App Service and PostgreSQL, are provisioned and managed using Bicep templates.
  - Version control is maintained for infrastructure code, ensuring that any change to infrastructure is traceable and auditable.
  - GitHub Actions workflows handle the automatic creation or update of resource groups, web apps, and databases in both Development and UAT environments.
- **Rollback Mechanism**: In case of failure, GitHub Actions use Bicep’s incremental deployment to automatically revert to the last successful deployment.

---

#### 4. Production Deployment
- **Trigger**: After successful testing in UAT, a pull request is made, triggering a production deployment.
- **Production Workflow**:
  - The same deployment process from UAT is applied to ensure consistency.
  - Application Insights is integrated to monitor performance, errors, and logs in real time.
- **Purpose**: Ensures that only thoroughly tested code is deployed to production, minimizing the chances of errors.

---

#### 5. Monitoring and Rollbacks
- **Monitoring**:
  - Azure Application Insights monitors all environments for performance issues, errors, and uptime.
  - Alerts are configured for key metrics, ensuring the team is notified immediately if an issue occurs.
- **Rollback Strategy**:
  - Automatic rollback is triggered if any failure occurs during deployment.
  - Manual rollback can be initiated by redeploying the previous successful release in the event of post-release issues.

---

#### 6. Manual Trigger Options
- **Manual Deployment**: Each deployment can also be manually triggered through GitHub Actions, providing flexibility for specific releases or updates that require manual intervention.

This strategy ensures that the release process is fully automated, scalable, and capable of quickly responding to any failures or issues while maintaining a stable, consistent infrastructure across all environments.


## Software Quality Assurance (SQA)

### Test plan# 

<!-- TODO: The following Test Plan sections contain a project-specific description of testing for this project.
- Testing Approach: A general overview of the plan for testing the entire system is given here. Included are how each major group of software features will be tested, major testing activities, techniques, and testing tools to be used.
- Tests to be Performed: This describe a detailed explanation of the tests that have been planned for the product.

Given the limited time and resources available for testing in this assignment, limit the scope to the tests to be performed on the backend API
-->
### Test Plan

#### Testing Approach

This project adopts a comprehensive testing approach focused on both **functional** and **unit tests** for the backend API. The goal is to ensure that the API endpoints and model components work as expected under various scenarios. We will leverage **pytest** for automation, running tests both during local development and within the CI pipeline. 

#### Functional Tests

Functional tests focus on validating the behavior of the Flask application routes, ensuring that key actions such as account creation, retrieval, updating, and deletion perform as expected. The tests simulate real-world interactions with the API to verify proper operation under various conditions.

Functional test cases include:

- **Test: Retrieve All Accounts**
  - Verifies that the API successfully retrieves all accounts as a JSON list.
  - **Test case**: `test_get_accounts()`

- **Test: Create Account**
  - Ensures a new account can be created with the proper inputs (name, currency, country).
  - **Test case**: `test_create_account()`

- **Test: Retrieve Account by ID**
  - Confirms that a specific account can be retrieved by its unique ID.
  - **Test case**: `test_get_single_account()`

- **Test: Update Account**
  - Validates the API’s ability to modify account details and ensure the changes are reflected.
  - **Test case**: `test_update_account()`

- **Test: Delete Account**
  - Ensures the API allows for deleting an account by its ID.
  - **Test case**: `test_delete_account()`

- **Test: Incorrect URL Handling**
  - Confirms that incorrect routes return a 404 status code, verifying error handling.
  - **Test case**: `test_dummy_wrong_path()`

#### Unit Tests

Unit tests focus on individual components of the backend, primarily the `Account` model, ensuring that each field and property is correctly initialized, and the default values behave as expected.

Unit test cases include:

- **Test: Account Model Creation**
  - Ensures that creating a new `Account` instance correctly initializes all fields (e.g., name, currency, account number, balance, status).
  - **Test case**: `test_create_account()`

- **Test: Default Account Status**
  - Verifies that when an account is created, the default status is set to 'Active'.
  - **Test case**: `test_default_status()`

#### Benefits of Testing

- **Early Detection**: Automated testing catches bugs early in the development cycle, preventing issues from reaching production.
- **Code Quality**: By validating key routes and model components, we ensure a robust, reliable codebase.
- **Automation**: Testing is integrated into the CI pipeline, meaning tests run on every push, ensuring the latest changes are always verified.
- **Regression Prevention**: Tests act as a safeguard, ensuring new changes do not inadvertently break existing functionality.
- **Continuous Monitoring**: Tests run in local and cloud development environments, providing consistent feedback to developers.

#### Tools and Techniques
- **Pytest**: A versatile testing framework used to execute both functional and unit tests.
- **Flask Testing Client**: Used to simulate HTTP requests for functional tests.
- **Continuous Integration (CI)**: Automated GitHub Actions workflows ensure tests run on each commit or pull request.

The test plan ensures that critical backend functions are thoroughly tested, helping maintain code quality and robustness throughout the development lifecycle.
### User Acceptance Testing (UAT)

User Acceptance Testing (UAT) is a crucial phase in the software testing lifecycle where the application is tested by the end users or business stakeholders to validate if it meets their requirements and works as expected in real-world scenarios. This testing is performed in the **UAT environment**, which mimics the production environment closely.

#### UAT Testing Approach

- **Goal**: Verify that all features meet the business needs and work as expected in a real-world scenario.
- **Testers**: Business stakeholders or a sample group of end users perform UAT.
- **Test Cases**: UAT focuses on functional validation from the user’s perspective, ensuring ease of use and completeness of features like account creation, updates, and deletion.
- **Process**:
  1. Testers perform key actions, such as creating or viewing accounts, and validate if results match expectations.
  2. Any issues found are reported, and the development team will address them before production deployment.
- **Final Review**: The system must pass UAT successfully before being promoted to the production environment.
