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

## Functional Requirements 

## Non-functional Requirements
### Security 
### Availability and Reliability 
### Recoverability
### Business Continuity
### Cost management
### System maintenance and support

## Software Modelling 
### Use Case and Sequential Model
### Entity Relationship Diagram
### Data Flow Diagram

## Software Quality Assurance (SQA) Requirements 
### Test plan