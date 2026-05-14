# Project: Identity Management and Access Control

This project illustrates the design, development, and security analysis of a microservices web architecture focused on identity management and access control. The infrastructure is designed to securely manage access to data (such as patient records and therapies), covering the entire application security lifecycle: from threat modeling to penetration testing.

---

## Architecture and Technologies

The infrastructure has been designed by isolating services into different network zones (Internet, Private Secured, Private Subnet) and running workloads inside isolated Docker containers.

The main technologies used include:
* Frontend/Backend: An application developed in Flask that handles the business logic and rendering of HTML dashboards.
* Reverse Proxy: An NGINX server located in a secure zone to filter and securely route incoming web traffic.
* Identity Provider (IdP): Keycloak, used to centralize authentication, user management, and the issuance of JWT tokens.
* Secrets Management: HashiCorp Vault, implemented to securely store application credentials and secrets.
* Database: PostgreSQL to ensure the secure persistence of relational data (users, patients, therapies).

---

## Authentication Flow (OIDC)

The system implements a secure authentication flow based on the OAuth2/OpenID Connect protocol:
1. The user attempts to access the application via a Browser.
2. If not authenticated, the Flask app performs a redirect (HTTP 302) to the login page managed by Keycloak.
3. Keycloak displays the form where the user enters their credentials.
4. Upon successful validation, Keycloak redirects the browser back to the Flask app, providing an Auth Code.
5. The Flask application makes a backend call to Keycloak to exchange the Auth Code for an Access Token and an ID Token.
6. The database tables are queried to retrieve information related to that specific user ID.
7. The Flask app sets the session cookie and securely renders the Dashboard.

---

## Security, Threat Modeling, and Analysis

The project includes an in-depth defensive analysis of the architecture:
* Threat Modeling: Using the IriusRisk framework to visually map assets, define Trust Boundaries between the internet and private subnets, and identify potential vulnerabilities.
* NIST Countermeasures: For all identified threats, the optimal security countermeasures were analyzed and documented based on international NIST standards.
* Penetration Testing: Execution of dynamic analysis on the infrastructure using security tools to validate the effectiveness of the implemented controls and identify any residual vulnerabilities.
