# RBAC System — Role-Based Access Control

A complete Spring Boot 3 application implementing Role-Based Access Control with JWT authentication.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.2 |
| Security | Spring Security 6 + JWT (jjwt 0.11.5) |
| Persistence | Spring Data JPA + Hibernate |
| Database | H2 (in-memory, zero setup) |
| Validation | Jakarta Bean Validation |
| Build | Maven |

---

## How to Import & Run in Eclipse

### Prerequisites
- Eclipse IDE for Enterprise Java (2023-03 or later)
- JDK 17+ installed and configured in Eclipse
- Maven (bundled with Eclipse — no separate install needed)

### Step 1 — Import the Project
1. Open Eclipse
2. Go to **File → Import → Maven → Existing Maven Projects**
3. Click **Browse** and select the `rbac-system` folder
4. Check `rbac-system/pom.xml` and click **Finish**
5. Wait for Maven to download all dependencies (watch the bottom progress bar)

### Step 2 — Verify Java 17
1. Right-click the project → **Properties → Java Build Path**
2. Confirm the JRE is Java 17 or higher
3. If not, go to **Window → Preferences → Java → Installed JREs** and add JDK 17

### Step 3 — Run the Application
1. Expand `src/main/java → com.rbac`
2. Right-click `RbacSystemApplication.java`
3. Select **Run As → Java Application**
4. Watch the console — you should see: `Started RbacSystemApplication`

### Step 4 — Verify It's Running
Open your browser and go to:
- **H2 Console**: http://localhost:8080/h2-console
  - JDBC URL: `jdbc:h2:mem:rbacdb`
  - Username: `sa`
  - Password: *(leave blank)*
- **Test API**: http://localhost:8080/api/test/public

---

## Default Users (seeded on startup)

| Username | Password | Role |
|---|---|---|
| `admin` | `admin123` | ADMIN |
| `moderator` | `mod123` | MODERATOR |
| `john` | `john123` | USER |

---

## Database Schema

```
permissions
-----------
id          BIGINT PK
name        VARCHAR UNIQUE NOT NULL
description VARCHAR

roles
-----
id          BIGINT PK
name        VARCHAR UNIQUE NOT NULL
description VARCHAR

role_permissions (join table)
-----------------------------
role_id       FK → roles.id
permission_id FK → permissions.id

users
-----
id       BIGINT PK
username VARCHAR UNIQUE NOT NULL
email    VARCHAR UNIQUE NOT NULL
password VARCHAR NOT NULL
enabled  BOOLEAN DEFAULT TRUE

user_roles (join table)
-----------------------
user_id FK → users.id
role_id FK → roles.id
```

---

## API Reference

### Authentication (no token required)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | Login, returns JWT token |
| POST | `/api/auth/register` | Register a new user |

**Login Request:**
```json
{
  "username": "admin",
  "password": "admin123"
}
```

**Login Response:**
```json
{
  "token": "eyJhbGci...",
  "type": "Bearer",
  "id": 1,
  "username": "admin",
  "email": "admin@rbac.com",
  "roles": ["ROLE_ADMIN"]
}
```

**Register Request:**
```json
{
  "username": "newuser",
  "email": "newuser@rbac.com",
  "password": "pass123",
  "roles": ["USER"]
}
```

---

### Users (requires Bearer token)

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/api/users` | ADMIN or READ_USER |
| GET | `/api/users/{id}` | ADMIN or READ_USER |
| GET | `/api/users/username/{username}` | ADMIN or READ_USER |
| PUT | `/api/users/{id}` | ADMIN or WRITE_USER |
| DELETE | `/api/users/{id}` | ADMIN or DELETE_USER |
| PATCH | `/api/users/{id}/assign-roles` | ADMIN only |
| PATCH | `/api/users/{id}/toggle-status` | ADMIN only |

---

### Roles (requires Bearer token)

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/api/roles` | ADMIN or READ_ROLE |
| GET | `/api/roles/{id}` | ADMIN or READ_ROLE |
| POST | `/api/roles` | ADMIN or WRITE_ROLE |
| PUT | `/api/roles/{id}` | ADMIN or WRITE_ROLE |
| DELETE | `/api/roles/{id}` | ADMIN only |
| PATCH | `/api/roles/{id}/assign-permissions` | ADMIN or WRITE_ROLE |

**Create Role Request:**
```json
{
  "name": "MANAGER",
  "description": "Manager role",
  "permissionIds": [1, 2, 4]
}
```

---

### Permissions (requires Bearer token)

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/api/permissions` | ADMIN or READ_PERMISSION |
| GET | `/api/permissions/{id}` | ADMIN or READ_PERMISSION |
| POST | `/api/permissions` | ADMIN or WRITE_PERMISSION |
| PUT | `/api/permissions/{id}` | ADMIN or WRITE_PERMISSION |
| DELETE | `/api/permissions/{id}` | ADMIN only |

**Create Permission Request:**
```json
{
  "name": "EXPORT_REPORT",
  "description": "Export report permission"
}
```

---

### Access Control Test Endpoints

| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/test/public` | No auth required |
| GET | `/api/test/user` | USER, MODERATOR, or ADMIN |
| GET | `/api/test/moderator` | MODERATOR or ADMIN |
| GET | `/api/test/admin` | ADMIN only |

---

## Using the Postman Collection

1. Open Postman
2. Click **Import** → select `RBAC_Postman_Collection.json`
3. Run **"Login (Admin)"** first — the token is saved automatically to `{{token}}`
4. All other requests use `{{token}}` automatically

---

## Project Structure

```
rbac-system/
├── pom.xml
└── src/
    └── main/
        ├── java/com/rbac/
        │   ├── RbacSystemApplication.java
        │   ├── config/
        │   │   ├── SecurityConfig.java
        │   │   └── DataInitializer.java
        │   ├── controller/
        │   │   ├── AuthController.java
        │   │   ├── UserController.java
        │   │   ├── RoleController.java
        │   │   ├── PermissionController.java
        │   │   └── TestController.java
        │   ├── dto/
        │   │   ├── request/   (LoginRequest, RegisterRequest, RoleRequest, PermissionRequest)
        │   │   └── response/  (JwtResponse, ApiResponse, UserResponse, RoleResponse, PermissionResponse)
        │   ├── entity/
        │   │   ├── User.java
        │   │   ├── Role.java
        │   │   └── Permission.java
        │   ├── exception/
        │   │   ├── GlobalExceptionHandler.java
        │   │   ├── ResourceNotFoundException.java
        │   │   └── DuplicateResourceException.java
        │   ├── repository/
        │   │   ├── UserRepository.java
        │   │   ├── RoleRepository.java
        │   │   └── PermissionRepository.java
        │   ├── security/
        │   │   ├── JwtUtils.java
        │   │   ├── JwtAuthenticationFilter.java
        │   │   ├── JwtAuthEntryPoint.java
        │   │   ├── UserDetailsImpl.java
        │   │   └── UserDetailsServiceImpl.java
        │   └── service/
        │       ├── UserService.java / impl/UserServiceImpl.java
        │       ├── RoleService.java / impl/RoleServiceImpl.java
        │       └── PermissionService.java / impl/PermissionServiceImpl.java
        └── resources/
            └── application.properties
```

---

## Common Issues & Fixes

**"Class not found" error in Eclipse**
→ Right-click project → Maven → Update Project → Check "Force Update" → OK

**Port 8080 already in use**
→ Change `server.port=8081` in `application.properties`

**Lombok annotations not recognized**
→ Install Lombok for Eclipse: download `lombok.jar`, run it as `java -jar lombok.jar`, point it to Eclipse, restart Eclipse

**H2 Console shows blank page**
→ Make sure you're using `http` not `https`, and the JDBC URL is exactly `jdbc:h2:mem:rbacdb`
