## Introduction 
The management of IE Bank Corp. has decided to enhance the bank account management system to improve functionality and user experience. The previous IT team initiated this project, and the new team is tasked with completing the remaining work to meet the bank's and its customers' needs.

The Key Features of the project:
* The web application will display a home page upon opening the root URL of the current website, providing users with easy navigation.
* The application will allow users to add a new field for bank account data, specifically for the country, enabling users to submit the account country when creating a new account.

Hence, the primary objectives of this software project include:
* Implementing a functional home page for the web application.
* Integrating a new field for account country submission during account creation.

## Assumptions and Constraints
### Assumptions
The successful development of the enhanced bank account management system depends on the key assumption that the **existing IT infrastructure** at IE Bank Corp. will remain **stable and accessible**, allowing for the continuation of previous work. Any changes to this assumption, such as existing code containing errors or being poorly written, could significantly impact the project's outcomes and requirements.

### Constraints
The main constraints of the account management system are:
* The system must comply with banking industry regulations and security standards, including data privacy laws such as **GDPR** for the storage and handling of customer information.
* The front-end of the web application is built using **Vue.js** (a JavaScript framework), and the back-end uses **Python APIs**. To ensure consistency and seamless integration, all new features should be developed using these same technologies.
## General System Description
### System Context
The IE Bank Account Management System allows users to manage their bank accounts through a web interface. It consists of a frontend (IE Bank Website), a backend (IE Bank API), and a database for storing account information (IE Bank Database - PostgreSQL).

* The IE Bank Website is the part of the system users see, allowing them to access and interact with the web application.
* The backend consists of what is running on behind the scenes, when the user presses a button on the interface or makes any interaction, the backend will respond by calling the API (Application Programming Interface) whenever an operation needs to be performed on the database. 

### Infrastructure Architecture Design
![](https://github.com/jafarobeidat/ie-bank-fe-2024/blob/main/Infrastructue%20Architecture%20Design%20Diagram.png)
### Environments Design
As for the environments of this project, three main environments were created: local, development, and UAT (user acceptance testing). The **local** environment is what is mainly used at the very early stages of development when developers are writing the first drafts of the code and testing it on their local machines. Once the code is stable, it moves to the **development** environment, where further integration and testing occur with a more realistic setup. Finally, the **UAT** environment is used for end-user testing to ensure that the application meets the requirements before it's deployed to production. Each environment plays a crucial role in the development lifecycle, ensuring quality and stability at different stages. 
As of Monday, the 14th of October 2024, the web application will be developed for the UAT environment. After that, users’ feedback will be reviewed to introduce new features, fix bugs, or proceed to deploy to the production environment.  
 
### Release Strategy
The release strategy follows a structured approach across the three environments mentioned before: **local**, development, and UAT. In the local environment, developers test code using local servers and configuration files, ensuring everything works, before pushing it to development.

Deployment is moving the runnable files/packages into an environment where the public can see/make use of. The deployment to both the **development **and the **UAT** environments was automated using GitHub actions which utilize workflows, these are like pipelines and are defined by one or more jobs, defined by one or more steps (which are run in order). Runners are machines that execute jobs in a GitHub Actions Workflow, they run the workflows (not code) when they’re triggered. 

The **development**environment uses automated CI/CD pipelines to build, test, and deploy code, utilizing Azure App Service and PostgreSQL for a fully integrated setup. Once stable, the code is deployed to **UAT**, where stakeholders perform user acceptance testing in a production-like environment. Each stage ensures quality and stability, with continuous monitoring and error tracking using Application Insights.

## Functional Requirements 
1. Create Account: Users can create an account by providing their name, selecting a currency, and choosing a country from a dropdown list. The new * * 2. account appears on the webpage immediately after successful submission.<br>
Error Handling on Account Creation: An error message is displayed if the account creation form is incomplete or if invalid currency details are provided.<br>
3. Retrieve All Accounts: Users can retrieve and view a list of all accounts, including details like account number, status, country, and balance, using an API GET request that updates the frontend dynamically.<br>
4. Retrieve Account by ID: Users can search for an account using the account number, with the backend sending the requested details through a GET API call, which then populates the webpage with real-time information.<br>
5. Check Currency Support: Users can check the supported currencies (e.g., USD, Euro) for each account directly from the webpage. The data is pulled from the backend using an API request.<br>
6. Account Balance Inquiry: Users can check their current balance, which is dynamically displayed and updated on the webpage through a backend API call.<bt>
7. Check Account Status: Users can check if their account is active or inactive, with the status visibly updated on the frontend through real-time data from the API.<br>
8. Make Deposits: Users can deposit funds into an account, with the backend updating the balance, which is reflected instantly on the webpage.<br>
9. Withdraw Funds: Users can withdraw funds, decreasing the account balance. A POST request updates the backend, and the new balance is shown on the webpage.<br>
10. Make Transfers Between Accounts: Users can transfer funds between two accounts, with one account’s balance decreasing and the other increasing in real time after the transfer, all in a single step.<br>
11. Edit Account Name: Users can edit their account’s name. A PUT request is sent to the backend to update the account, and changes are reflected immediately on the frontend.<br>
12. Change Account Currency: Users can change the currency supported by their account. The backend validates the currency, and updates are reflected on the webpage.<br>
13. Update Account Country: Users can update their account’s country of registration through a dropdown menu. The change is updated in the backend via a PUT request and reflected on the webpage.<br>
14. Delete Account: Users can delete an account using its unique ID. A DELETE request removes the account from the database, and the webpage updates to reflect the deletion.<br>
15. Display Account Activity (Log): Users can view their account activity, such as deposits, withdrawals, and transfers, which is retrieved via API requests and displayed on the webpage.<br>
16. Account Search: Users can search for specific accounts by name, country, or account number, with the filtered results displayed on the Accounts page.<br>
17. Real-time Balance Update After Transactions: Any deposit, withdrawal, or transfer made by the user immediately updates the balance in real time on the frontend.<br>
18. Form Validation: When users fill out forms to create or update accounts, the system automatically validates fields like currency, country, and name, ensuring accurate inputs.<br>
19. Multiple Account Management: Users can manage multiple accounts simultaneously by viewing, updating, or deleting them from the same Accounts page.<br>
20. The API ensures that each action is specific to the chosen account.
Automated Infrastructure Deployment: The system uses Bicep files and parameter configurations to automate infrastructure provisioning for Development and UAT environments, scaling App Services and PostgreSQL servers based on traffic and load. Each deployment stage is isolated and managed with proper environment configurations.
## Non-functional Requirements
### Security
For our project, we need to make sure all data is sent securely using HTTPS and SSL certificates, and we should turn off insecure connections like HTTP. We’ll use Azure Active Directory for user logins and set permissions so only authorized people can access the app and database. To keep the network safe, we’ll restrict access to specific IP addresses. Sensitive data, like passwords and keys, should be stored securely in Azure Key Vault. Lastly, we’ll protect the app from attacks by using Azure’s DDoS protection and firewalls.
### Availability and Reliability
To ensure reliability, the system should have redundancy across multiple regions to avoid single points of failure, with automatic failover tested monthly. Continuous monitoring should detect any issues, with alerts sent to the support team, ensuring a 15-minute response time. Backups must be done daily and stored across regions, with recovery times of 30 minutes or less. The system should aim for minimal failures, ensuring at least 200 hours between them, and quick repairs within 30 minutes. Regular stress tests should verify the system's ability to handle high loads efficiently. 
### Recoverability
For the bank web app, the recoverability requirements are essential for ensuring minimal service disruption and data loss during failures. First, the system should implement frequent automated backups, ideally every 30 minutes, to secure critical data and reduce potential data loss. Second, a Recovery Time Objective (RTO) of under 30 minutes should be established, enabling swift restoration of the system to its last operational state. Third, geographic redundancy is crucial, with key services and data replicated across multiple regions to facilitate quick failover in the event of a local data center failure. Additionally, a comprehensive disaster recovery plan must be maintained, detailing procedures for various failure scenarios, and regularly updated and tested to ensure readiness during incidents. Finally, continuous monitoring tools should be employed to track system health and performance, triggering alerts for immediate corrective actions when failures occur, thereby enhancing the overall system recoverability.
### Business Continuity
As for business continuity requirements, the web app should be able to continue functioning as much as possible when a disaster happens. So, to achieve that, a copy of accounts’ data (PostgreSQL database) should be stored in multiple datacenters across the region; mainly far away from users, for backup. Additionally, the application should utilize redundant systems, including load balancers and failover servers, to automatically reroute traffic to functional components if any part of the system fails. Regular disaster recovery drills should be conducted to test the effectiveness of the recovery plan and ensure that personnel are familiar with their roles during a disaster. A clear communication plan must be established to inform users of the status of the service during a disaster, including ongoing issues, expected recovery times, and alternative methods for accessing critical services. Finally, establishing service level agreements (SLAs) with clear uptime and recovery time objectives will help manage customer expectations and reinforce trust with users.
### Cost management
We can consider utilizing Azure's Business Critical database tier, which offers top-tier failure resilience by maintaining multiple isolated replicas. This option comes with a cost of approximately 790€ per month, based on a yearly commitment and 10GB of storage. However, by exploring **Reserved Instances**, which offer discounts for 1-year or 3-year commitments, we could potentially reduce this monthly cost.<br>

PostgreSQL Database: This is likely our primary choice, offering a cost-effective solution at around 140€ per month for 10GB of storage in Spain. It aligns well with our needs, making it a practical option. Additionally, leveraging **auto-scaling** features can help ensure that we are not over-provisioning resources, reducing costs during periods of lower demand. <br>

Azure Application Insights: While this service may be free up to 1,000 API calls, it charges 0.009€ for each additional request. Given that we expect around 7,000 daily API calls (one per bank member), the estimated daily cost would be $0.06€. To further optimize, we can consider **batching API requests** or adjusting polling intervals to minimize the number of API calls, potentially reducing this cost. Also, adjusting the **data retention period** for logs in Application Insights could lower storage costs by retaining data only as long as necessary. <br>

For overall cost management, we can implement **cost alerts and budgeting tools** through Azure’s cost management features, ensuring we’re notified of any unexpected spending spikes. We should also explore the pricing differences between Azure regions, as selecting a **less expensive region** could yield further savings.<br><br>

Overall Estimated Cost Per Day: 4.7€<br>
Overall Estimated Cost Per Month: 140€ (potential for further savings through cost optimization)<br><br>
### System maintenance and support
To ensure the bank web app operates smoothly, several system maintenance and support requirements must be implemented. First, regular software updates should be scheduled to apply security patches and performance improvements without disrupting user access. Second, a monitoring system must be in place to track performance metrics, error logs, and system health, enabling quick detection and resolution of issues. Third, user support should be provided through a dedicated help desk or support ticketing system to address customer inquiries and technical problems promptly. Fourth, documentation for system architecture, APIs, and user procedures should be maintained and updated regularly to assist developers and users. Lastly, a disaster recovery and incident response plan should be established, outlining steps to restore services and maintain data integrity during unexpected outages or failures.

## Software Modelling 
### Use Case and Sequential Model
![Use case & Sequential Model Diagram](https://github.com/jafarobeidat/ie-bank-fe-2024/blob/main/Use%20Case%20%26%20Sequential%20Model.png)
### Entity Relationship Diagram
![ERD](https://github.com/jafarobeidat/ie-bank-fe-2024/blob/main/ERD.png)
<br>As per this milestone (Monday October 14th, 2024) the features of our web app do not require more than one main table, the accounts table. As per the ERD above, our accounts table has six fields which are described in the following data dictionary: <br>
![Data Dictionary](https://github.com/jafarobeidat/ie-bank-fe-2024/blob/main/Data%20Dictionary.png)
<br>
We can create a Countries table (Country_Id & Counrty), but it would be redundant at this phase, could be reviewed in upcoming phases. For now, we will only have one table without any relationships.
### Data Flow Diagram
![DFD](https://github.com/jafarobeidat/ie-bank-fe-2024/blob/main/Screenshot%202024-10-13%20191418.png)
## Software Quality Assurance (SQA) Requirements 
### Test plan
•	The functional testing component is implemented through a series of automated tests that ensure key functionalities are working correctly. For example, the test_get_accounts function confirms that a GET request to the /accounts endpoint returns a 200 OK status, validating that the application retrieves account data properly. Similarly, the test_create_account function tests that valid POST requests to create accounts respond with a 201 Created status, while the test_create_account_missing_fields checks that incomplete requests trigger a 400 Bad Request status. Additional scenarios are covered, such as testing for 404 errors when accessing nonexistent paths, ensuring robustness in the application's response to user actions.<br><br>

•	Unit testing is employed to verify the integrity of individual components, particularly the Account model. The test_create_account function ensures that when a new account is instantiated, all fields—such as name, currency, and country—are correctly initialized. Assertions within this test check that the account_number is generated, the balance starts at zero, and the status defaults to "Active." This rigorous examination of each field not only confirms the correctness of the model's logic but also helps catch potential issues early in the development process, fostering greater reliability and maintainability in the overall application.<br><br>

•	User Acceptance Testing (UAT) phase in my project is designed to involve real users who will interact with the application in an environment that mirrors production. During this phase, users will execute tasks such as creating accounts and making transactions. The tests will assess whether the application meets their needs and expectations. Any discrepancies identified during this phase, such as unexpected behaviors or missing functionalities, will be documented for resolution prior to the application’s deployment. This approach not only validates the application's usability but also ensures that it aligns with user requirements, ultimately enhancing user satisfaction upon release.
