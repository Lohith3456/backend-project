# Backend API Documentation

## 1. Overview

This document describes the API routes currently implemented in this backend. The API is an Express application backed by PostgreSQL through TypeORM.

- **Base URL:** `http://localhost:4000` by default; the port is configurable with `PORT`.
- **API prefix:** `/api`
- **Content type:** JSON request bodies are parsed by `express.json()`.
- **Authentication:** HTTP-only cookies containing a signed access token and a rotating refresh token. The API does not use a bearer-token `Authorization` header.
- **CORS:** Allows the origin in `FRONTEND_URL`, or `http://localhost:3000` when unset, with credentials enabled. Browser clients must send credentials for cookie-based requests.

All paths below are relative to the backend host. No API version prefix is implemented.

## 2. Route Index

| Area | Method | Endpoint | Purpose | Authentication |
|---|---|---|---|---|
| Authentication | POST | `/api/auth/login` | Verify credentials and create an authenticated session | Not required |
| Authentication | POST | `/api/auth/refresh` | Rotate a refresh token and issue new session cookies | Refresh cookie required |
| Authentication | POST | `/api/auth/logout` | Revoke the presented refresh token, if found, and clear session cookies | Not required |
| Admin | GET | `/api/admin/dashboard` | Return the admin dashboard placeholder and authenticated user claims | Access cookie; `admin` role |
| User | GET | `/api/user/dashboard` | Return the user dashboard placeholder and authenticated user claims | Access cookie; `user` role |

These are all routes registered in the current `src` tree. There are no implemented `PUT`, `PATCH`, or `DELETE` API routes.

## 3. Authentication and Shared Request Behavior

### Cookies

Successful login and refresh responses set:

| Cookie | Contents | Lifetime | Attributes |
|---|---|---|---|
| `access_token` | JWT signed with `JWT_ACCESS_SECRET`; expires in 15 minutes | 15 minutes | `HttpOnly`, `Secure`, `SameSite=Strict` |
| `refresh_token` | Random opaque token; its bcrypt hash is stored server-side | 7 days | `HttpOnly`, `Secure`, `SameSite=Strict` |

The `Secure` attribute requires HTTPS-capable requests for browsers to send/set these cookies. The application does not configure a different cookie policy for local development.

The access JWT claims are `sub` (user ID), `tenantId`, `role`, and `email`. JWT signing also adds the standard `iat` and `exp` claims. Protected routes use the `access_token` cookie only.

### Middleware and CORS

Application middleware is installed in `src/app.ts` in this order:

1. CORS with one configured origin and `credentials: true`.
2. Express JSON body parsing.
3. Cookie parsing.
4. Route mounting.

The admin and user routers apply `protect` and then `requireRole(...)` to all routes in that router. A missing, invalid, or expired access cookie receives `401`; an authenticated request with the wrong role receives `403`.

No custom request validation framework, centralized error handler, API rate limiter, or explicit CSRF middleware is present in the source.

### Error handling note

The documented statuses below are explicitly returned by route or authentication middleware code. No route-level handling is defined for unexpected database, signing, or other asynchronous errors; the project has no custom Express error middleware. Default Express/parser error behavior should not be treated as a stable JSON API contract.

## 4. Authentication

### 4.1 Log in

**`POST /api/auth/login`**

Verifies the tenant, user, password, and role; creates an access JWT and a persisted refresh-token hash; then sets both cookies.

- **Controller/route file:** `src/routes/auth.routes.ts`
- **Authentication required:** No
- **Headers:** `Content-Type: application/json`
- **Path/query parameters:** None
- **Request body:**

  | Field | Type | Required | Description |
  |---|---|---|---|
  | `email` | string | Yes | User email |
  | `password` | string | Yes | Plain-text password for comparison against the stored bcrypt hash |
  | `tenantSlug` | string | Yes | Tenant slug used to locate the tenant |

- **Success (`200 OK`):** Sets `access_token` and `refresh_token`.

  ```json
  {
    "role": "user",
    "email": "person@example.com"
  }
  ```

- **Explicit error responses:**

  | Status | Response | Condition |
  |---|---|---|
  | `400 Bad Request` | `{"message":"email, password and tenantSlug are required"}` | One or more required fields are missing/falsy |
  | `401 Unauthorized` | `{"message":"Invalid credentials"}` | Tenant/user is missing or inactive, password is incorrect, or no user role is found |

- **Flow:** Resolve the tenant by slug; reject an inactive/missing tenant; find the user by tenant ID and email; reject an inactive/missing user; compare the supplied password with `users.passwordHash`; find the user's tenant role; sign the access JWT; generate a random refresh token and bcrypt-hash it; save a refresh-token row; set both cookies and return role/email.
- **Data/services:** TypeORM repositories for `tenants`, `users`, `user_roles`, and `refresh_tokens`; `bcryptjs`, Node `crypto`, and `jsonwebtoken`. No external service is called.
- **Validation details:** Only presence/falsy checks are implemented. Email shape, string types, password policy, and unknown body fields are not explicitly validated here.

### 4.2 Refresh session

**`POST /api/auth/refresh`**

Validates and rotates the refresh token, then issues a new access JWT and refresh cookie.

- **Controller/route file:** `src/routes/auth.routes.ts`
- **Authentication required:** A valid, unexpired `refresh_token` cookie; an access token is not required.
- **Headers:** Browser clients need credentials enabled to send the cookie. No JSON body is read.
- **Path/query parameters:** None
- **Request body:** None
- **Success (`200 OK`):** Replaces both cookies and returns:

  ```json
  {
    "role": "user",
    "email": "person@example.com"
  }
  ```

- **Explicit error response:** `401 Unauthorized` with `{"message":"Unauthorized"}` if the refresh cookie is absent, no active unexpired stored token matches, the user is missing/inactive, or the user's role cannot be found.
- **Flow:** Read `refresh_token`; load non-revoked token records and compare the raw cookie with each stored bcrypt hash, skipping expired rows; if matched, mark the old token revoked; load and validate the user and role; sign a new access JWT; create and persist a new hashed refresh token; set replacement cookies and return role/email.
- **Data/services:** TypeORM repositories for `refresh_tokens`, `users`, and `user_roles`; `bcryptjs`, Node `crypto`, and `jsonwebtoken`. No external service is called.
- **Implementation detail:** A matched token is revoked before the user and role checks. If either check fails, the request returns `401` after revocation.

### 4.3 Log out

**`POST /api/auth/logout`**

Attempts to revoke the refresh token cookie, clears both authentication cookies, and reports logout.

- **Controller/route file:** `src/routes/auth.routes.ts`
- **Authentication required:** No access-token authentication middleware. The refresh cookie is optional.
- **Headers:** Browser clients need credentials enabled to send cookies. No JSON body is read.
- **Path/query parameters:** None
- **Request body:** None
- **Success (`200 OK`):**

  ```json
  {
    "message": "Logged out"
  }
  ```

- **Explicit error responses:** None are defined by the route.
- **Flow:** If a refresh cookie exists, load non-revoked refresh-token rows and compare the cookie with stored hashes; revoke the first match; clear both cookies; return the success response. The route returns the same success response when there is no cookie or no matching token.
- **Data/services:** TypeORM `refresh_tokens` repository and `bcryptjs` for matching/revocation. No external service is called.

## 5. Admin

### 5.1 Admin dashboard

**`GET /api/admin/dashboard`**

Returns a placeholder dashboard message with the authenticated JWT claims.

- **Controller/route file:** `src/routes/admin.routes.ts`
- **Authentication and authorization:** Requires a valid `access_token` cookie and role exactly equal to `admin`.
- **Headers:** Browser clients need credentials enabled to send the cookie. No request body or special application header is required.
- **Path/query parameters:** None
- **Success (`200 OK`):**

  ```json
  {
    "message": "Admin dashboard",
    "user": {
      "sub": "USER_UUID",
      "tenantId": "TENANT_UUID",
      "role": "admin",
      "email": "admin@example.com",
      "iat": 1730000000,
      "exp": 1730000900
    }
  }
  ```

  The IDs, email, and timestamp values above are illustrative. `user` is the decoded JWT payload; `iat` and `exp` are JWT-generated timestamp claims.

- **Explicit error responses:**

  | Status | Response | Condition |
  |---|---|---|
  | `401 Unauthorized` | `{"message":"Unauthorized"}` | Access cookie absent or JWT verification fails |
  | `403 Forbidden` | `{"message":"Forbidden"}` | Decoded user is absent or role is not `admin` |

- **Flow:** Router middleware verifies the access cookie with `JWT_ACCESS_SECRET` and attaches claims to `req.user`; role middleware checks for `admin`; the handler returns a fixed message and `req.user`.
- **Data/services:** No database repository or external service is used by this handler. Authentication verifies a JWT only.

## 6. User

### 6.1 User dashboard

**`GET /api/user/dashboard`**

Returns a placeholder dashboard message with the authenticated JWT claims.

- **Controller/route file:** `src/routes/user.routes.ts`
- **Authentication and authorization:** Requires a valid `access_token` cookie and role exactly equal to `user`.
- **Headers:** Browser clients need credentials enabled to send the cookie. No request body or special application header is required.
- **Path/query parameters:** None
- **Success (`200 OK`):**

  ```json
  {
    "message": "User dashboard",
    "user": {
      "sub": "USER_UUID",
      "tenantId": "TENANT_UUID",
      "role": "user",
      "email": "person@example.com",
      "iat": 1730000000,
      "exp": 1730000900
    }
  }
  ```

  The IDs, email, and timestamp values above are illustrative. `user` is the decoded JWT payload; `iat` and `exp` are JWT-generated timestamp claims.

- **Explicit error responses:**

  | Status | Response | Condition |
  |---|---|---|
  | `401 Unauthorized` | `{"message":"Unauthorized"}` | Access cookie absent or JWT verification fails |
  | `403 Forbidden` | `{"message":"Forbidden"}` | Decoded user is absent or role is not `user` |

- **Flow:** Router middleware verifies the access cookie with `JWT_ACCESS_SECRET` and attaches claims to `req.user`; role middleware checks for `user`; the handler returns a fixed message and `req.user`.
- **Data/services:** No database repository or external service is used by this handler. Authentication verifies a JWT only.

## 7. Data Model and Persistence

The TypeORM entities in `src/entities/` map to these PostgreSQL tables:

| Table | API usage | Relevant data |
|---|---|---|
| `tenants` | Login | Tenant slug, active state, generated ID |
| `users` | Login and refresh | Tenant ID, email, password hash, active state, generated ID |
| `user_roles` | Login and refresh | User ID, tenant ID, role (`admin` or `user`) |
| `refresh_tokens` | Login, refresh, logout | Bcrypt token hash, user/tenant IDs, expiration, revoked state |

The configured TypeORM data source uses PostgreSQL. `synchronize: true` is enabled, so TypeORM synchronizes the configured entity schema at startup. Database connection settings are supplied through `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, and `DB_NAME`.

There are no separately defined service or repository classes. Routes call TypeORM repositories directly. The only configured external dependency is the PostgreSQL database; the inspected API code does not call third-party HTTP services or other external systems.

## 8. Validation, Authorization, and Operational Notes

- `protect` reads `req.cookies.access_token`, verifies it with `JWT_ACCESS_SECRET`, and attaches decoded claims to the request. Missing or invalid tokens return `401`.
- `requireRole` performs an exact role-string comparison and returns `403` for a mismatch.
- Authentication cookies are `HttpOnly`, `Secure`, and `SameSite=Strict`; the access cookie lasts 15 minutes and refresh cookie lasts 7 days.
- Login checks only that `email`, `password`, and `tenantSlug` are truthy, then uses generic `401` messaging for credential/tenant/role failures.
- Refresh tokens are stored as bcrypt hashes and rotated on successful refresh. Logout performs a hash comparison and revokes a matching, non-revoked token.
- No custom API error envelope or centralized exception handling is implemented. Responses for unexpected failures, unmatched paths, and malformed JSON are not specified by the route code.
- The source does not identify any deprecated, duplicate, or otherwise unused API routes. The two dashboard endpoints are distinct by path and role, although their placeholder response logic is structurally similar.
- Startup loads environment variables through `dotenv/config`, initializes the database, and starts listening only after database initialization succeeds. If initialization fails, the process logs the error and exits.

## 9. Source Map

| Concern | Source |
|---|---|
| Middleware setup and route mounting | `src/app.ts` |
| Startup and listening port | `src/server.ts` |
| PostgreSQL / TypeORM configuration | `src/config/data-source.ts` |
| Access-token and role middleware | `src/middleware/auth.middleware.ts` |
| Login, refresh, logout | `src/routes/auth.routes.ts` |
| Admin dashboard | `src/routes/admin.routes.ts` |
| User dashboard | `src/routes/user.routes.ts` |
| Entity/table definitions | `src/entities/Tenant.ts`, `src/entities/User.ts`, `src/entities/UserRole.ts`, `src/entities/RefreshToken.ts` |
