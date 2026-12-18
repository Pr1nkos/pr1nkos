# Serafim · Java Backend & Application Security

I build Spring Boot services with explicit access rules, transactional updates and tests that check who can read or change data.

## SecureTrack · AppSec workflow

A private MVP for tracking security findings from assignment to independent review. A developer submits a fix, a second person reviews it, and both decisions appear in the finding’s history.

- **Identity and isolation** — Keycloak, OpenID Connect and PKCE. The Java API checks the JWT issuer and audience and scopes queries to the organization in the signed token.
- **Consistency** — PostgreSQL transactions keep state changes and audit events together. Revision checks prevent two developers from claiming the same finding.
- **Verification** — Spring Security and MockMvc tests cover cross-organization access, conflicting updates and self-approval. A Playwright test exercises the Vue client with three accounts across two organizations.

## Public code

| Project | Engineering focus | Stack |
| --- | --- | --- |
| [Breakfix Shop](https://github.com/Pr1nkos/breakfix-shop) | Local security training lab with paired examples of application behavior and fixes | Java 21, Spring Boot, Maven |
| [Island Simulation](https://github.com/Pr1nkos/island-simulation) | Configurable ecosystem simulation with scheduled jobs and a web interface | Java 21, Spring Boot, Gradle |
| [Large-file processing](https://github.com/Pr1nkos/analyzeTextFromGZ) | Concurrent processing of large compressed text inputs | Java 21, Gradle |
| [Auto Catalog](https://github.com/Pr1nkos/AutoCatalogSystem) | Web application with persistent storage and schema changes | Jakarta Servlet, Hibernate, Liquibase, PostgreSQL |

## Technical focus

**Backend** · Java 21 · Spring Boot · Spring Security · REST · JDBC · JPA / Hibernate<br>
**Data and identity** · PostgreSQL · Liquibase · Keycloak · OAuth 2.0 · OpenID Connect<br>
**Testing and delivery** · JUnit · MockMvc · Playwright · Gradle · Maven · Docker Compose
