# Blog Management System

A REST API for managing blog posts, built with NestJS, TypeORM, and PostgreSQL. It covers user registration and login with JWT, role-based access control, and paginated blog listing with tag filtering.

## Features

- JWT authentication with a global guard; routes are private unless marked `@Public()`
- Role-based access control with two roles, `admin` and `editor`
- Blog CRUD with pagination and filtering by tag
- Request validation with `class-validator` and a global exception filter for consistent error responses
- Soft delete for users
- Swagger documentation
- Dockerfile for containerized runs

## Tech stack

NestJS 11, TypeScript, TypeORM, PostgreSQL, JWT, bcrypt, Swagger, Jest

## Getting started

### Prerequisites

- Node.js 18 or later
- A running PostgreSQL instance

### Installation

```bash
npm install
```

### Environment variables

Create a `.env` file in the project root:

| Variable | Description |
| --- | --- |
| `NODE_ENV` | Set to `development` to let TypeORM synchronize the schema |
| `DB_HOST` | PostgreSQL host |
| `DB_PORT` | PostgreSQL port |
| `DB_USERNAME` | Database user |
| `DB_PASSWORD` | Database password |
| `DB_NAME` | Database name |
| `DB_SSL` | Set to `true` to connect over SSL |
| `JWT_SECRET` | Secret used to sign access tokens |
| `JWT_EXPIRES_IN` | Token lifetime, for example `1d` |

### Running

```bash
# development with watch mode
npm run start:dev

# production
npm run build
npm run start:prod
```

The API listens on port `3000` under the `/api` prefix. Swagger UI is served at `http://localhost:3000/api`.

### Docker

```bash
docker build -t blog-management-system .
docker run --env-file .env -p 3000:3000 blog-management-system
```

## API overview

All routes are prefixed with `/api` and require a `Bearer` token unless noted.

| Method | Route | Access | Description |
| --- | --- | --- | --- |
| POST | `/auth/register` | Public | Create an account |
| POST | `/auth/login` | Public | Log in and receive a token |
| GET | `/blogs` | Authenticated | List blogs; supports `page`, `limit`, and `tags` (comma-separated) |
| GET | `/blogs/:id` | Authenticated | Get one blog |
| POST | `/blogs` | Admin, Editor | Create a blog |
| PUT | `/blogs/:id` | Admin, Editor | Update a blog |
| DELETE | `/blogs/:id` | Admin | Delete a blog |
| GET | `/users` | Authenticated | List users |
| PATCH | `/users/:id` | Authenticated | Update a user |
| DELETE | `/users/:id` | Authenticated | Soft-delete a user |

Available tags: `tech`, `lifestyle`, `education`, `politics`, `health`.

## Project structure

```
src/
├── auth/      registration and login
├── blogs/     blog entity, DTOs, controller, service
├── users/     user entity, DTOs, controller, service
├── common/    guards, decorators, filters, interceptors, base entity
└── config/    database configuration
```

## Tests

```bash
npm run test       # unit tests
npm run test:e2e   # end-to-end tests
```
