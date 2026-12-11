# Spring Authorization Server with JPA

A Spring Authorization Server sample that demonstrates persistence-backed OAuth2 authorization data and related identity entities using JPA.

> Repository name note: the repository name contains `3.1.1`, but the inspected Maven configuration identifies Spring Boot 2.7.4 and Spring Authorization Server 0.3.1. The repository name should not be interpreted as the framework version.

## Technology

- Java 17
- Spring Boot 2.7.4
- Spring Authorization Server 0.3.1
- Spring Security
- Spring Data JPA / Hibernate
- MySQL
- Maven

## Persistence model

The project includes JPA-backed entities/configuration for users, roles, registered clients, authorizations, consents, and JWK-related data.

## Configuration

The inspected development configuration uses port `9090` and issuer `http://localhost:9090`. The application expects a MySQL schema compatible with the configured JPA validation mode; create and configure the schema before starting the application.

## Run locally

1. Install JDK 17 and Maven.
2. Create a local MySQL database and schema.
3. Supply database credentials and issuer settings through environment variables or untracked local configuration.
4. Run `mvn spring-boot:run`.

## Security and maintenance

Development database credentials were present in configuration during the source review. Rotate any exposed credentials, remove them from Git history, and externalize secrets. Review redirect URI validation, client authentication, key storage/rotation, TLS, and authorization policies before deployment.

## Status

Learning project for Spring Authorization Server and JPA integration. Align framework versions and migrate to supported releases before using this as a new production foundation.