# Task Management API

A task management REST API built with **ASP.NET Web API 2** on **.NET Framework 4.7.2** using **Entity Framework 6** (Code First + Migrations) and **Unity** for dependency injection. The solution is split into three clean layers: **DAL** (data access), **BLL** (business logic) and the **Web API** host.

Use it to manage **users**, **projects** and **tasks** — where every task belongs to a project and is assigned to a user.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Data Model](#data-model)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Clone the repository](#1-clone-the-repository)
  - [2. Set up the database](#2-set-up-the-database)
  - [3. Configure the connection string](#3-configure-the-connection-string)
  - [4. Build and run](#4-build-and-run)
- [API Reference](#api-reference)
  - [Users](#users-apiusers)
  - [Projects](#projects-apiprojects)
  - [Tasks](#tasks-apitasks)
- [Configuration & Dependency Injection](#configuration--dependency-injection)
- [Known Limitations & Notes](#known-limitations--notes)
- [Walkthrough Video](#walkthrough-video)

---

## Features

- CRUD endpoints for **Users**, **Projects** and **Tasks**
- User registration
- Tasks are linked to a **Project** and an **assigned User**
- Layered architecture with interfaces for repositories and services
- DTOs to keep the API contract separate from database entities
- Dependency injection via **Unity** (`Unity.WebApi`)
- Entity Framework **Code First migrations**
- JSON-only responses (XML formatter removed)
- Sample database included as `TMA.bacpac`

---

## Architecture

The solution follows a classic 3-tier / N-tier design. Dependencies flow downward: **Web API → BLL → DAL**.

```
┌──────────────────────────────────────────────┐
│              TaskManagement (Web API)         │
│  Controllers  ·  UnityConfig  ·  WebApiConfig │
│  Global.asax  ·  Web.config                   │
└───────────────────────┬──────────────────────┘
                        │ depends on
┌───────────────────────▼──────────────────────┐
│                    BLL                        │
│  Services (Task / User / Project)             │
│  DTOs  ·  Service Interfaces                  │
└───────────────────────┬──────────────────────┘
                        │ depends on
┌───────────────────────▼──────────────────────┐
│                    DAL                        │
│  Repositories  ·  Repository Interfaces       │
│  EF Models  ·  TaskContext  ·  Migrations     │
└──────────────────────────────────────────────┘
```

- **TaskManagement** — ASP.NET Web API host, routing, controllers and DI wiring.
- **BLL** — business rules, validation, mapping between DTOs and entities.
- **DAL** — Entity Framework `DbContext`, entity models, generic + specific repositories.

---

## Tech Stack

| Area | Technology |
| --- | --- |
| Runtime | .NET Framework 4.7.2 |
| Web framework | ASP.NET Web API 2 (`Microsoft.AspNet.WebApi` 5.2.9) |
| ORM | Entity Framework 6.5.1 (Code First + Migrations) |
| DI container | Unity 5.11.10 + Unity.WebAPI 5.4.0 |
| Serialization | Newtonsoft.Json 13.0.3 |
| Mapping | AutoMapper 10.0.0 (referenced in BLL) |
| Database | Microsoft SQL Server |
| IDE | Visual Studio 2022 |

NuGet packages are restored from each project's `packages.config`.

---

## Project Structure

```
Task-Management/
├── TaskManagement.sln              # Solution file
├── TMA.bacpac                      # Sample SQL Server database backup
├── Adv.net Task.mp4                # Project walkthrough video
│
├── TaskManagement/                 # Web API layer
│   ├── App_Start/
│   │   ├── UnityConfig.cs          # DI registrations
│   │   └── WebApiConfig.cs         # Attribute routing + JSON config
│   ├── Controllers/
│   │   ├── UserController.cs       # api/users
│   │   ├── ProjectController.cs    # api/projects
│   │   └── TaskController.cs       # api/tasks
│   ├── Views/                      # Empty shared MVC views
│   ├── Global.asax(.cs)            # Application start-up
│   ├── Web.config                  # Connection string + EF config
│   └── TaskManagement.csproj
│
├── BLL/                            # Business Logic layer
│   ├── DTOs/                       # Request/response contracts
│   ├── Interfaces/                 # ITaskService, IUserService, IProjectService
│   └── Services/                   # TaskService, UserService, ProjectService
│
├── DAL/                            # Data Access layer
│   ├── Models/
│   │   ├── User.cs
│   │   ├── Project.cs
│   │   ├── Task.cs
│   │   ├── Attachment.cs
│   │   └── TaskContext.cs          # EF DbContext
│   ├── Interfaces/                 # Repository contracts
│   ├── Repositories/               # Generic + specific repositories
│   ├── Migrations/                 # EF migrations (initDB)
│   └── App.config
│
└── packages/                       # Restored NuGet packages
```

---

## Data Model

Three main entities are persisted by `TaskContext` (`Users`, `Projects`, `Tasks`). An `Attachment` entity exists in the code but is **not** part of the current `DbContext`.

```
User 1 ──── * Task * ──── 1 Project
              │
              └── (Attachment — defined, not mapped)
```

### User
| Field | Type | Notes |
| --- | --- | --- |
| `UserId` | int | Primary key, identity |
| `Name` | string(100) | Required |
| `Email` | string(100) | Required |
| `Password` | string(100) | Required (stored as plain text — see notes) |
| `AssignedTasks` | `ICollection<Task>` | Navigation property |

### Project
| Field | Type | Notes |
| --- | --- | --- |
| `ProjectId` | int | Primary key, identity |
| `Title` | string(100) | Required |
| `Description` | string | Optional |
| `CreatedAt` | DateTime | Required |
| `Tasks` | `ICollection<Task>` | Navigation property |

### Task
| Field | Type | Notes |
| --- | --- | --- |
| `TaskId` | int | Primary key, identity |
| `Title` | string(100) | Required |
| `Description` | string | Optional |
| `Deadline` | DateTime | Required |
| `Status` | string(50) | e.g. `Todo`, `InProgress`, `Done` |
| `ProjectId` | int | FK → `Project` (cascade delete) |
| `AssignedToUserId` | int | FK → `User` (cascade delete) |

---

## Getting Started

### Prerequisites

- **Visual Studio 2022** (with the *ASP.NET and web development* workload)
- **.NET Framework 4.7.2** Developer Pack
- **SQL Server** (LocalDB, Express or full) with **SQL Server Management Studio** (optional but recommended)
- NuGet package restore enabled

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd Task-Management
```

Open `TaskManagement.sln` in Visual Studio.

### 2. Set up the database

You have two options — pick one.

**Option A: Restore the included `.bacpac` (fastest)**

1. In SSMS, right-click **Databases** → **Import Data-tier Application…**
2. Select `TMA.bacpac` and import it as a database named **`TMA`**.

Or with the command-line tool:

```bash
sqlpackage /Action:Import \
  /SourceFile:"TMA.bacpac" \
  /TargetServerName:"localhost" \
  /TargetDatabaseName:"TMA"
```

**Option B: Use Entity Framework migrations**

Create an empty `TMA` database, then run in the **Package Manager Console** (default project: `DAL`):

```powershell
Update-Database
```

This applies the `initDB` migration and creates the `Users`, `Projects` and `Tasks` tables.

### 3. Configure the connection string

The connection string ships pointing at a developer machine. Update it in
`TaskManagement/Web.config` to match your SQL Server instance:

```xml
<connectionStrings>
  <add name="TaskContext"
       connectionString="data source=YOUR_SERVER; initial catalog=TMA; integrated security=true;"
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

> `data source` examples: `localhost`, `.\SQLEXPRESS`, `(localdb)\MSSQLLocalDB`.
> If you use SQL authentication, replace `integrated security=true` with `user id=...; password=...`.

### 4. Build and run

1. In Visual Studio, set **TaskManagement** as the startup project.
2. Press **F5** (or `Ctrl+F5`).
3. IIS Express starts at `https://localhost:44329/`.

The API is served under `/api/...`. A quick smoke test:

```bash
curl https://localhost:44329/api/projects
```

---

## API Reference

Base URL (local): `https://localhost:44329`

All request/response bodies are JSON. Errors return `400 BadRequest` with a message, missing resources return `404 NotFound`.

### Users — `api/users`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/users` | List all users |
| `GET` | `/api/users/{id}` | Get a user by id |
| `POST` | `/api/users/register` | Register a new user |
| `PUT` | `/api/users/{id}` | Update a user |
| `DELETE` | `/api/users/delete/{id}` | Delete a user |

**Register / Update body** (`UserRegisterDto`):

```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "secret"
}
```

**Response** (`UserDto` — password is never returned):

```json
{
  "userId": 1,
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

### Projects — `api/projects`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/projects` | List all projects |
| `GET` | `/api/projects/{id}` | Get a project by id |
| `POST` | `/api/projects` | Create a project |
| `PUT` | `/api/projects/{id}` | Update a project |
| `DELETE` | `/api/projects/{id}` | Delete a project |

**Create body** (`ProjectCreateDto`):

```json
{
  "title": "Website Redesign",
  "description": "Marketing site refresh",
  "createdAt": "2026-01-15T00:00:00Z"
}
```

**Update body** (`ProjectUpdateDto`):

```json
{
  "title": "Website Redesign v2",
  "description": "Updated scope"
}
```

### Tasks — `api/tasks`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/tasks` | List all tasks |
| `GET` | `/api/tasks/{id}` | Get a task by id |
| `POST` | `/api/tasks` | Create a task |
| `PUT` | `/api/tasks/{id}` | Update a task |
| `DELETE` | `/api/tasks/{id}` | Delete a task |

**Create / Update body** (`TaskCreateDto` / `TaskUpdateDto`):

```json
{
  "title": "Design landing page",
  "description": "Hero section and CTA",
  "deadline": "2026-02-01T00:00:00Z",
  "status": "Todo",
  "projectId": 1,
  "assignedToUserId": 1
}
```

Creating a task validates that the **assigned user** and the **project** exist; otherwise it returns `400`.

**Response** (`TaskDto`):

```json
{
  "taskId": 1,
  "title": "Design landing page",
  "status": "Todo",
  "projectId": 0
}
```

> The service currently does not populate `ProjectId` in the returned DTO, so it may come back as `0`.

---

## Configuration & Dependency Injection

- **Routing** — `App_Start/WebApiConfig.cs` enables attribute routing (`MapHttpAttributeRoutes`) plus a conventional `api/{controller}/{id}` route. The XML formatter is removed so responses are JSON by default.
- **DI** — `App_Start/UnityConfig.cs` registers repositories and services, then installs `UnityDependencyResolver`:

  ```csharp
  container.RegisterType<ITaskRepository, TaskRepository>();
  container.RegisterType<IUserRepository, UserRepository>();
  container.RegisterType<IProjectRepository, ProjectRepository>();

  container.RegisterType<ITaskService, TaskService>();
  container.RegisterType<IUserService, UserService>();
  container.RegisterType<IProjectService, ProjectService>();
  ```

- **Startup** — `Global.asax.cs` calls `WebApiConfig.Register` and `UnityConfig.RegisterComponents` in `Application_Start`.

---

## Known Limitations & Notes

This project is a learning/demo application. Before using it in production, consider:

- **No authentication or authorization.** Endpoints are open; there is no token/JWT/session handling.
- **Passwords are stored in plain text.** Add hashing (e.g. BCrypt/PBKDF2) before persisting.
- **No pagination or filtering** on list endpoints.
- **`Attachment` is defined but not mapped** in `TaskContext`, and no attachment endpoints exist yet.
- **Connection string is hard-coded** to a sample server; always configure per environment.
- **`GetAllTasks` / `GetTaskById`** return a reduced DTO (`TaskId`, `Title`, `Status`); `ProjectId` exists on the DTO but is not currently populated by the service.
- The `DAL` project contains some legacy/duplicate files (`Repository.cs`, `GenericRepository.cs`, `TaskContext1.cs`) kept for reference; the active implementations are `GenericRepository<T>` subclasses.

---

## Walkthrough Video

A full project walkthrough is included in the repository root:

```
Adv.net Task.mp4
```

---

## License

No license file is included. Add one if you intend to distribute or open-source this project.
