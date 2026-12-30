# Laravel API

REST API for the shop domain, implemented with Laravel, Sanctum, MySQL, and L5-Swagger. It provides products, categories, customers, orders, and token-based authentication.

## Features

- Registration, login, current-user lookup, and logout with Laravel Sanctum.
- Public product/category reads.
- Authenticated customer and order operations.
- Product/category authorization using Sanctum abilities, roles, and policies.
- Product pagination, filtering, and sorting.
- OpenAPI documentation generated through L5-Swagger.
- PHPUnit feature tests and Vite frontend asset configuration.

## Main endpoints

All API routes are under `/api`:

- `/api/auth`: register, login, current user, and logout.
- `/api/products`: list, retrieve, create, update, and delete products.
- `/api/categories`: list, retrieve, create, update, and delete categories.
- `/api/customers`: authenticated customer CRUD operations.
- `/api/orders`: authenticated order listing, creation, and retrieval.
- `/api/health`: health check.

## Configuration

Copy `.env.example` to `.env` and configure at least the application key and database connection:

```env
APP_KEY=
APP_URL=http://127.0.0.1:8000
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecommerce
DB_USERNAME=root
DB_PASSWORD=
BENCHMARK_MODE=false
L5_SWAGGER_GENERATE_ALWAYS=false
```

In the repository-level Compose setup, Laravel is served through Nginx on port `8000`, while the PHP application container communicates with MySQL over the internal Docker network.

## API documentation

When the application is available:

- Swagger/OpenAPI UI: `http://localhost:8000/docs`
- Source specification: [`../docs/openapi-laravel.yaml`](../docs/openapi-laravel.yaml)
- Application routes: [`routes/api.php`](routes/api.php)

## Package commands

The declared Composer scripts include:

```text
composer run setup  Install dependencies, generate the key, migrate, and build assets
composer run dev    Start the Laravel development workflow
composer run test   Run the Laravel test suite
```

Frontend asset scripts are declared in `package.json`:

```text
npm run dev
npm run build
```

## Docker

The project includes application and Nginx Dockerfiles and is available through the `laravel-api` and `laravel-nginx` services in the repository-level `docker-compose.yml`.

## Postman

Use the repository collection [`postman/LAB11 - Laravel API.postman_collection.json`](../postman/LAB11%20-%20Laravel%20API.postman_collection.json) with [`postman/laravel-local.postman_environment.json`](../postman/laravel-local.postman_environment.json). The default environment URL is `http://localhost:8000`.
