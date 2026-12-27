![Serafim Kosach — Java Backend & Application Security](./assets/serafim-backend.svg)

I build Java services for a trading platform. My work spans order processing, database performance and application security. I previously mentored web development students at Pavlov University.

[LinkedIn](https://www.linkedin.com/in/pr1nkos/?locale=en-US) · [Security lab](https://github.com/Pr1nkos/breakfix-shop) · [Java projects](https://github.com/Pr1nkos?tab=repositories&language=java)

## Selected public projects

| Project | What to explore |
| :--- | :--- |
| **[Breakfix Shop](https://github.com/Pr1nkos/breakfix-shop)** | Compare application behavior before and after a fix in a local Java and Spring Boot security lab. |
| **[Island Simulation](https://github.com/Pr1nkos/island-simulation)** | Compare a console simulation with a Spring Boot version that uses scheduled jobs, YAML configuration and a web UI. |
| **[Large-file processing](https://github.com/Pr1nkos/analyzeTextFromGZ)** | See how Java workers process compressed text files concurrently. |
| **[Auto Catalog](https://github.com/Pr1nkos/AutoCatalogSystem)** | Follow a request from a Jakarta servlet to Hibernate and PostgreSQL. Liquibase manages the schema. |

## SecureTrack · Private MVP

SecureTrack tracks security findings from assignment to independent review. A developer submits a fix, a second person reviews it, and the audit history records both decisions.

- **Access control** — Keycloak handles sign-in with OpenID Connect and PKCE. The API validates the JWT issuer and audience and limits queries to the organization in the signed token.
- **Consistency** — PostgreSQL transactions keep state changes and audit events together. Revision checks prevent two developers from claiming the same finding.
- **Tests** — Spring Security and MockMvc tests cover cross-organization access, conflicting updates and self-approval. A Playwright test exercises the Vue client across two organizations.

## Tools I use

**Backend** · Java · Kotlin · Spring Boot · Spring Security · REST · JDBC · JPA / Hibernate  
**Data & messaging** · PostgreSQL · Redis · Apache Kafka · Liquibase  
**Identity** · Keycloak · OAuth 2.0 · OpenID Connect  
**Testing & delivery** · JUnit · MockMvc · Playwright · Gradle · Maven · Docker Compose
