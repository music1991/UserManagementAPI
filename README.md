# User Management API

REST API built with **ASP.NET Core 8** to manage users, their addresses and their education history,
with **JWT authentication, refresh tokens and role-based authorization**.

Frontend client: [users-app](https://github.com/music1991/users-app)

## Tech stack

- ASP.NET Core 8 Web API, C#
- Entity Framework Core 8 — SQL Server (development) and PostgreSQL (production)
- JWT Bearer authentication with refresh tokens, BCrypt password hashing
- Swagger / OpenAPI
- Docker (multi-stage build) for deployment on Render

## Architecture

Layered structure with dependency injection:

```
UserManagementAPI/
├── Controllers/   # Auth, Users, Address, Studies
├── Services/      # business logic behind interfaces (IAuthService, IUserService, ...)
├── Data/          # ApplicationDbContext (EF Core)
├── Models/        # User, Address, Study, SessionLog, UserRole
├── DTOs/          # request / response contracts
└── Migrations/    # EF Core migrations
```

## API

| Area | Endpoints |
|---|---|
| Auth | `POST /api/auth/register`, `login`, `refresh-token`, `logout`, `update-password` |
| Users | `GET /api/users` (admin), `GET /api/users/{id}` (admin), `GET /api/users/me`, `PUT /api/users/{id}/email`, `PUT /api/users/{id}/role` (admin), `DELETE /api/users/{userId}` (admin) |
| Addresses | `GET /api/address/me`, `POST /api/address`, `PATCH /api/address/{id}`, `DELETE /api/address/{id}`, `GET /api/address/user/{userId}` (admin) |
| Studies | `GET /api/studies/me`, `POST /api/studies`, `PATCH /api/studies/{studyId}`, `DELETE /api/studies/{studyId}`, `GET /api/studies/user/{userId}` |

Full interactive documentation is available in Swagger at `/swagger`.

## Getting started

Requirements: .NET 8 SDK and SQL Server LocalDB (or update the connection string).

```bash
git clone https://github.com/music1991/UserManagementAPI.git
cd UserManagementAPI/UserManagementAPI
dotnet run
```

In development the API applies the EF Core migrations automatically on startup, creating the database,
the tables and an initial admin user. Swagger opens at `https://localhost:{port}/swagger`
(the port is set in `Properties/launchSettings.json`).

**Demo admin:** `admin@test.com` / `hola123`

### Configuration

`appsettings.{Environment}.json` holds the connection string (`ConnectionStrings:DefaultConnection`),
the JWT settings (`Jwt:Key`, `Jwt:Issuer`, `Jwt:Audience`) and the allowed CORS origins.
In production these values are overridden with environment variables
(e.g. `ConnectionStrings__DefaultConnection`, `Jwt__Key`).

> The production build is a public demo: on startup it recreates the database and seeds the demo admin.

### Docker

```bash
docker build -t user-management-api .
docker run -p 10000:10000 user-management-api   # listens on port 10000
```
