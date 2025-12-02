# jeraghe-go-back-end (go-server)

This repository contains a Go backend built with the [Fiber](https://github.com/gofiber/fiber) web framework. It acts as:

- A public JSON API that serves data directly from a PostgreSQL database via GORM.
- A gateway/proxy that forwards authenticated private API requests to a separate Django backend.

The project is structured to keep configuration, routing, middleware, models, and services clearly separated.

## High-level Architecture

- `main.go`
  - Bootstraps the Fiber app (`config.SetupFiber`).
  - Connects to Redis (`config.ConnectRedis`) and PostgreSQL via GORM (`config.ConnectGORM`).
  - Loads environment configuration and secrets from `.env` (`config.SecretKeyLoader`).
  - Wires routes through `controller.ControllerRoute`.
  - Attaches global database middleware and error middleware from `middleware`.

- `config/`
  - `fiber.go` – configures the Fiber app, including:
    - CORS for local frontends and the Django service.
    - Rate limiting via `fiber/middleware/limiter` (50 requests / minute per IP).
  - `base.go` – loads `.env` using `godotenv` and reads environment variables like `JWT_SECRET`.
  - `database.go`, `redis.go` – (not shown here) handle DB and Redis connections.

- `controller/`
  - `api.go` – defines `ControllerRoute`:
    - Registers **public** routes under `/api/public`.
    - Sets up **private** routes under `/api/private/*` and proxies them to Django using `proxys.ProxyToDjango`.
  - `router.go` – gathers all public routes (`GetAllRoutes`) from `routes/publicRouter` and `routes/enum`.

- `routes/`
  - `publicRouter/` – contains lists of `types.PathRouter` for public endpoints:
    - `category.go` – `/category/` (GET) – public category data.
    - `contract.go` – `/contact/` (GET) – contact/user information (requires auth).
    - `profile.go` – profile-related endpoints (requires auth).
    - `idea.go` – idea list and detail endpoints (requires auth).
  - `enum/enum.go` – `/enum/work-experience-levels/` (GET) – public enum data.
  - `protectedRoute.go` – defines regex-based protection rules that decide which `/api/private/*` URLs require authentication.

- `proxys/djangoProxy.go`
  - Forwards any `/api/private/*` request to the Django API defined by `DJANGO_API` (default `http://127.0.0.1:8000`).
  - Copies HTTP method, body, and headers (including `Authorization`).
  - Handles media responses under `/media/` and sets proper content types and cache headers.
  - Logs forwarded requests and errors using the `middleware` logging helpers.

- `middleware/`
  - `middleware.go`, `errorhandler.go` – provide:
    - `DBMiddleware` to attach the GORM database to the request context.
    - Error handling and logging helpers (`LogStartupInfo`, `LogStartupError`, `LogSystemError`, etc.).
    - `ConditionalAuth` which applies auth based on `routes.GetProtectionRules`.

- `models/`
  - GORM models for core entities:
    - `categoryModel.go`, `contactModel.go`, `profileModel.go`, `profileSkillModel.go`, `profileSkillItemsModel.go`, `ideaModel.go`, `tagModel.go`, and supporting `baseModel.go` and `enums/`.
  - These models are used by services in `service/` to query and update the database.

- `service/`
  - `base/` – general services like category and contact (`GetCategoryService`, `GetContactUserService`).
  - `profile/` – profile-related services (`GetProfileData`, `GetProfileSkill`, `GetProfileSkillItems`, `GetProfileSkillItem`).
  - `idea/` – idea-related services (`GetUserIdeaListService`, `GetIdeaUserService`).
  - `enums/` – enum-related services such as `GetProficiencyEnum` used by the `/enum/work-experience-levels/` route.

- `types/`
  - `pathType.go` – defines `PathRouter` struct which links a path, HTTP method, handler, and `RequiresAuth` flag. Public routes are registered using slices of `PathRouter`.

## Public vs Private APIs

- **Public API (`/api/public/...`)**
  - Directly handled by Fiber handlers defined in `service/` and registered through `routes/publicRouter`.
  - Examples:
    - `GET /api/public/category/` – list categories (no auth).
    - `GET /api/public/enum/work-experience-levels/` – list work experience levels (no auth).
    - `GET /api/public/get-profile/` – get profile data (requires auth in handler/service).
    - `GET /api/public/get-idea-list/` – get user ideas (requires auth in handler/service).

- **Private API (`/api/private/...`)**
  - All private endpoints are proxied to the Django backend via `proxys.ProxyToDjango`.
  - `routes.GetProtectionRules` defines which paths require authentication:
    - Login, register, token verify, and token refresh paths are allowed without auth.
    - All other `/api/private/auth/...` and `/api/private/profile/...` routes require auth.

## Configuration and Environment

Environment variables (typically loaded from a `.env` file) include:

- `ENV` – application environment (`development`, `production`, etc.).
- `PORT` – port to run the Fiber server (default: `8080`).
- `JWT_SECRET` – JWT secret used for auth and must not be empty.
- `DJANGO_API` – base URL of the Django backend (default: `http://127.0.0.1:8000`).
- Database and Redis connection variables (e.g., `DATABASE_URL`, `REDIS_URL` or equivalent) as expected by `config.ConnectGORM` and `config.ConnectRedis`.

## Running the Project

1. **Install Go dependencies**
   ```bash
   go mod tidy
   ```

2. **Create a `.env` file** at the project root with at least:
   ```env
   ENV=development
   PORT=8080
   JWT_SECRET=your_jwt_secret_here
   DJANGO_API=http://127.0.0.1:8000
   # plus your DB and Redis connection variables
   ```

3. **Run the server**
   ```bash
   go run main.go
   ```

4. **Access endpoints**
   - Public: `http://localhost:8080/api/public/...`
   - Private (proxied to Django): `http://localhost:8080/api/private/...`

## Development Notes

- Rate limiting and CORS are enabled globally through `config.SetupFiber`.
- Database and Redis must be available for the server to start; on failure, startup logs will show an error and the app will not run.
- Logging in `middleware` is used throughout for startup messages, forwarded requests, and error reporting.

