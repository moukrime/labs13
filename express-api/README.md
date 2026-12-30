# Express API

REST API for shop products and categories, implemented with Node.js and Express. It uses MySQL for persistence, JWT for authentication, request validation with `express-validator`, and Swagger UI for API documentation.

## Features

- User registration, login, token refresh, current-user lookup, and account deletion.
- Public product and category reads.
- Authenticated product/category writes with admin authorization where required.
- Product pagination and the optional `with-category` creation endpoint.
- OpenAPI JSON and Swagger UI endpoints.
- Jest/Supertest tests and ESLint configuration.

## Main endpoints

The API is mounted on the following prefixes:

- `/api/auth`: register, login, refresh, and current-user operations.
- `/api/products`: list, retrieve, create, update, and delete products.
- `/api/categories`: list, retrieve, create, update, and delete categories.
- `/health`: health check.

## Configuration

The application reads configuration from environment variables. Important values are:

```env
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=product_db
JWT_SECRET=replace-me
JWT_REFRESH_SECRET=replace-me
JWT_EXPIRES_IN=1h
JWT_REFRESH_EXPIRES_IN=7d
CORS_ORIGIN=http://localhost:3000
BENCHMARK_MODE=false
```

The defaults are defined in `src/config/db.js` and `index.js`; use explicit secrets and database credentials outside local development.

## API documentation

When the API is available:

- Swagger UI: `http://localhost:3000/api-docs`
- OpenAPI JSON: `http://localhost:3000/api-docs.json`
- Source specification: [`openapi.yaml`](openapi.yaml)

## Package commands

The declared npm scripts are:

```text
npm start             Start the API
npm run dev           Start with nodemon
npm test              Run Jest tests
npm run test:coverage Run Jest with coverage
npm run lint          Run ESLint
```

## Docker

The project has a `Dockerfile` and is also available as the `express-api` service in the repository-level `docker-compose.yml`. The default container port is `3000`.

## Postman

Use the repository collection [`postman/LAB11 - Express API.postman_collection.json`](../postman/LAB11%20-%20Express%20API.postman_collection.json) with [`postman/express-local.postman_environment.json`](../postman/express-local.postman_environment.json). The default environment URL is `http://localhost:3000`.
