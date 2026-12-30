# Spring API

REST API for the shop domain, implemented with Spring Boot 3, Java 21, Spring Data JPA, Spring Security, JWT, and MySQL.

## Features

- Registration, login, and JWT refresh.
- Role-based access for `USER`, `MANAGER`, and `ADMIN` users.
- Products with pagination, sorting, search, and CRUD operations.
- Categories with CRUD operations and product lookup.
- Orders with role-aware listing and retrieval.
- Health endpoints and generated OpenAPI/Swagger documentation.
- JUnit integration tests and JaCoCo coverage configuration.

## Main endpoints

- `/api/auth`: register, login, and refresh a JWT.
- `/api/products`: paginated list, search, retrieve, create, update, and delete.
- `/api/categories`: list, retrieve, create, update, delete, and list category products.
- `/api/orders`: list, retrieve, create, and delete orders.
- `/health` and `/api/health`: health checks.

Product pagination accepts `page`, `per_page`, `size`, and `limit`; sorting accepts fields such as `id`, `name`, `price`, and `stock`.

## Configuration

The default settings are in `src/main/resources/application.properties`. Common overrides are:

```env
SERVER_PORT=8080
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/spring_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=
SPRING_JPA_DDL_AUTO=update
JWT_SECRET=replace-me
JWT_EXPIRATION_MS=86400000
APP_SEED_ENABLED=true
APP_ADMIN_USERNAME=admin
APP_ADMIN_EMAIL=admin@example.com
APP_ADMIN_PASSWORD=Admin123!
BENCHMARK_MODE=false
```

Use a strong JWT secret and administrator password outside local development.

## API documentation

When the application is available:

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`
- Source specification: [`../docs/openapi-spring.yaml`](../docs/openapi-spring.yaml)

## Maven wrapper commands

The project includes Maven wrapper scripts. The declared build is Maven-based:

```text
./mvnw spring-boot:run   Start the application
./mvnw test              Run tests
./mvnw verify            Build and generate the JaCoCo report
```

On Windows, use `mvnw.cmd` instead of `./mvnw`.

## Docker

The project includes a `Dockerfile` and is available as the `spring-api` service in the repository-level `docker-compose.yml`. The default container port is `8080`.

## Postman

Use the repository collection [`postman/LAB11 - Spring API.postman_collection.json`](../postman/LAB11%20-%20Spring%20API.postman_collection.json) with [`postman/spring-local.postman_environment.json`](../postman/spring-local.postman_environment.json). The default environment URL is `http://localhost:8080`.
