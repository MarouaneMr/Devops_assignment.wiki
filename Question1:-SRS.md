Welcome to the Devops_assignment wiki!

# Introduction
## Objective
The creation of a bank account management system, which has been in need of multiple implementations, is continuing with this project. Prior to going live in production, new features will be created and the web application will be placed into a UAT for testing. 

## New capabilities and characteristics
* When inputting the "root url," adding a home page.
* When creating a new account, let users add a new field called "country" to the Bank Accounts data. 
* Create functional and unit tests for the code of the backend API.
* Select the branch-based workflow approach Git-hub flow.
* To enable application monitoring, use Azure Application Insights.
* Create a User Acceptance Testing (UAT) environment that will be used to test the application before it is made public, simulating the production environment.


# Constraints
* Deployments were regularly removed from the Azure interface when using a free Azure subscription.
* Choosing an area (for the hosting site) that was not selected by other students was restricted while using the same resource group. Even though there were enough regions for everyone, deploying to Azure revealed a "error".
* Installing and maintaining all necessary dependencies. * Adaptation and comprehension of the provided code model. 

# General System Description
## System
Implementing the Banking System software necessitates: 
* Frontend: what users see and interact with; 
* Backend: frontend's underlying logic, including necessary databases;
* Infrastructure: Azure deployment
It will have 3 main deploying environments:
* Development: for Azure
* Local: on computer (locally)
* UAT: for user acceptance testing

## System architecture design
### Frontend: 
Both development and UAT environments will be deployed using a ".yml" file on the frontend. 'launch.json' and 'tasks.json' are also included for local deployment. Additionally, all of the web app's aesthetics will be implemented in the source code, which will mostly be written in Vue.js. The 'index.js' file will list the potential routes and connect them to the appropriate components. This part will include the '.env' files for three environments, 'NODE_ENV', 'VUE_APP_ROUTE_URL', and 'VUE_APP_ENV_VAR_FILLE_NAME'.

### Backend:
The deployment of both development and UAT environments will be handled via a '.yml' file on the backend. 'launch.json' will also be included for local deployment. The majority of the backend api's logic and code are developed in Python. Choosing the right deployment environment and building the database will depend heavily on the 'init' file in this section. The environments' setup (such as establishing variables for debugging) will be done in conjunction with the specification and implementation of the "function tests" and "unit tests."

### Infrastructure:
The Azure deployment will make advantage of the infrastructure. For development and UAT specifications, a '.yml' file will be utilised. Along with the location for Azure hosting, all the specifications for both environments will be specified. 

## Release Strategy & Environments Design
For the deployment of development and UAT environments, "Github" will be a key tool. For each repository (frontend, backend, and infrastructure), a github workflow will be created with all the variables and secrets defined in each repository's '.yml' file. Since all modifications will be made in VSCode, they must be committed and pushed in order to activate the workflows and ensure that everything is operating as intended. It serves as the link between regional code and Azure. 

# Functional Requirements
* Git, Node.js, Python, Flask, SQLAlchemy, SQLLite, Visual Studio Code, GitHub, an Azure subscription, and an Azure Service Principal are required as dependencies.
* Branching and release strategy creation are necessary for new features.
* Setup and implementation of the github procedure for unification. 
* Development environment and app deployment to the cloud. 
* Developing functional and unit tests for the UAT environment.
* A database is needed to store data about banking customers. 

# Interface Requirements

* From the main page, the user may access Skull or Accounts by just clicking a diverting button. The user may return to the home page by just clicking a button on the Skull and Accounts pages in the same way. 
* User may add bank accounts using the main interface. The database will then be updated with the fresh data. 

# Non-functional Requirements
## System Maintenance & Support
A more effective banking system may be achieved by keeping the following components updated:
* Business continuity 
* Security 
* Availability 
* Reliability 
# Software Modeling
## Use Case & Sequential Model
## Class model
## Database Modeling

# SQA Requirements
## Test Plan