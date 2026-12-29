# Authora — Library Management Backend

A RESTful library management backend built with Java and Spring Boot. Authora supports book inventory operations and library member management through a layered application architecture.

## Features

- Create, read, update, and delete book records
- Search catalog data by title or author
- Create and manage library members
- Track member allotment workflows
- Persistent relational entity mapping with Spring Data JPA
- H2 support for local development and testing
- PostgreSQL/MySQL configuration for deployment

## Technology

- Java 17+
- Spring Boot 3
- Spring Web
- Spring Data JPA
- Maven
- PostgreSQL / MySQL
- H2

## Architecture

```text
HTTP clients
    |
    v
REST Controllers
    |
    v
Service layer
    |
    v
Repositories
    |
    v
JPA entities / relational database
```

The project separates HTTP handling, business rules, persistence access, and domain entities.

```text
src/main/java/com/testing/testing/
  controller/    REST endpoints
  service/       Business logic
  repository/    Spring Data repositories
  entity/        JPA entities
  TestingApplication.java
src/test/        Spring test setup
pom.xml          Maven dependencies
```

## API overview

The application currently exposes controller endpoints for book and member operations. Start with the controller classes under `src/main/java/com/testing/testing/controller` for the exact route set and request/response shapes.

## Run locally

Requirements:

- JDK 17 or newer
- Maven 3.9+ or the Maven Wrapper

```powershell
.\mvnw.cmd spring-boot:run
```

For environments without the wrapper executable, use:

```powershell
mvn spring-boot:run
```

The application uses `src/main/resources/application.properties` for database and server configuration.

To keep local setup reproducible, provide environment-specific database properties rather than committing database credentials.

## Tests

```powershell
.\mvnw.cmd test
```

Additional endpoint tests, persistence integration tests, and validation/security tests should be added as the API grows.

## Engineering improvements roadmap

- Add OpenAPI / Swagger documentation
- Introduce DTO and validation layers
- Add pagination and filtering
- Add authentication and role-based authorization
- Add transaction and concurrency tests for allotment workflows
- Add Docker Compose for application and database startup
- Add CI with build, test, and coverage reporting

## License

MIT
