# Backend API Labs

This repository contains three implementations of the same shop backend API, plus database, OpenAPI, Docker, benchmark, and Postman resources.

## Projects

| Project | Stack | Local URL | Documentation |
| --- | --- | --- | --- |
| [Express API](express-api/README.md) | Node.js, Express, MySQL, JWT | `http://localhost:3000` | `http://localhost:3000/api-docs` |
| [Laravel API](laravel-api/README.md) | PHP 8.3+, Laravel, Sanctum, MySQL | `http://localhost:8000` | `http://localhost:8000/docs` |
| [Spring API](spring-api/README.md) | Java 21, Spring Boot, JPA, MySQL, JWT | `http://localhost:8080` | `http://localhost:8080/swagger-ui.html` |

All three APIs expose product and category operations. Authentication and authorization are implemented with JWT in Express/Spring and Sanctum in Laravel. The Laravel implementation also exposes customers and orders; Spring exposes orders and product search.

## Repository layout

- `express-api/`, `laravel-api/`, `spring-api/`: the three API projects.
- `database/`: shared MySQL initialization and benchmark SQL files.
- `docs/`: exported OpenAPI specifications for each API.
- `postman/`: Postman collections and local environments.
- `jmeter/`: JMeter benchmark plans and product IDs.
- `scripts/`: benchmark/reset helpers.
- `docker-compose.yml`: MySQL and API container orchestration.

## Docker services

The Compose configuration defines MySQL plus the three APIs. The default host ports are:

- MySQL: `3306`
- Express: `3000`
- Laravel through Nginx: `8000`
- Spring: `8080`

The Compose file supplies development defaults for database credentials and application settings. Set an `APP_KEY` before starting the Laravel service; production deployments should also replace the development secrets and passwords.

## Postman

Import one local environment and the matching collection:

| API | Environment | Collection |
| --- | --- | --- |
| Express | [`express-local.postman_environment.json`](postman/express-local.postman_environment.json) | [`LAB11 - Express API.postman_collection.json`](postman/LAB11%20-%20Express%20API.postman_collection.json) |
| Laravel | [`laravel-local.postman_environment.json`](postman/laravel-local.postman_environment.json) | [`LAB11 - Laravel API.postman_collection.json`](postman/LAB11%20-%20Laravel%20API.postman_collection.json) |
| Spring | [`spring-local.postman_environment.json`](postman/spring-local.postman_environment.json) | [`LAB11 - Spring API.postman_collection.json`](postman/LAB11%20-%20Spring%20API.postman_collection.json) |

The environments use the default local URLs and provide variables for `baseUrl`, `token`, `refreshToken`, `userToken`, and resource IDs. Run registration/login requests first, then use the returned token in authenticated requests. The collections include health/documentation checks, authentication, product/category operations, and authorization checks.

For cross-framework product benchmarks, import [`LAB12 - Benchmark produits.postman_collection.json`](postman/LAB12%20-%20Benchmark%20produits.postman_collection.json). It uses `springUrl`, `expressUrl`, `laravelUrl`, and one product ID variable per API.

## OpenAPI specifications

- [Express OpenAPI](docs/openapi-express.yaml)
- [Laravel OpenAPI](docs/openapi-laravel.yaml)
- [Spring OpenAPI](docs/openapi-spring.yaml)

The Express application also keeps its runtime specification at [`express-api/openapi.yaml`](express-api/openapi.yaml); the Laravel and Spring applications use the exported specifications in `docs/` for repository documentation.

## Notes

- The benchmark mode is controlled by `BENCHMARK_MODE` and changes write/authentication behavior for performance measurements. Use it only in an isolated development or benchmark environment.
- Database initialization is handled by the SQL files mounted by `docker-compose.yml`.
- This repository contains separate implementations for comparison; they are not intended to share application dependencies or source code.
