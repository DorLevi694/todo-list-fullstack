# Todo List — Full-Stack Web Application

A full-stack task management application built with **Angular 12** on the frontend and **ASP.NET Core 5 Web API** on the backend, backed by a **SQL Server** database via Entity Framework Core.

---

## Tech Stack

| Layer    | Technology                          |
| -------- | ----------------------------------- |
| Frontend | Angular 12, Angular Material, RxJS  |
| Backend  | ASP.NET Core 5 Web API, C#          |
| Database | SQL Server, Entity Framework Core 5 |

---

## Project Structure

```
todo-list-fullstack/
├── client/          # Angular 12 SPA
└── server/          # ASP.NET Core 5 Web API
```

### Client (`/client`)

```
src/app/
├── components/       # Shared UI components (home, nav-bar, not-found)
├── core/             # Guards, models, services
├── material/         # Angular Material module
├── todo-lists/       # Todo list feature module (lazy-loaded)
└── share/            # Shared module (components, validations)
```

### Server (`/server`)

```
├── Controllers/      # API endpoints (TodoItems, TodoLists)
├── Contracts/        # Repository interfaces
├── DataModels/       # Entities and DTOs
├── Services/         # Repository implementations
├── Mappers/          # Entity ↔ DTO mapping
├── Data Access/      # EF Core DbContext
├── Migrations/       # EF Core database migrations
└── Utilities/        # Helpers (string validation, etc.)
```

---

## Features

- View, create, update, and delete **Todo Lists**
- View, create, update, and delete **Todo Items** within a list
- Angular Material UI with a custom theme
- Client-side routing with lazy-loaded feature modules
- Route guards for protected navigation
- RESTful API with full CRUD operations
- CORS configured for local development
- Swagger UI for API exploration

---

## Prerequisites

| Tool        | Version |
| ----------- | ------- |
| Node.js     | 14+     |
| Angular CLI | 12+     |
| .NET SDK    | 5.0     |
| SQL Server  | 2017+   |

---

## Setup

### 1. Database

1. Open `server/appsettings.json` and update the connection string if needed:
   ```json
   "ConnectionStrings": {
     "TodosDb": "Data Source=localhost;Initial Catalog=TodosDB;Integrated Security=true;"
   }
   ```
2. Apply the EF Core migrations to create the database:
   ```bash
   cd server
   dotnet ef database update
   ```

### 2. Backend

```bash
cd server
dotnet restore
dotnet run
```

The API starts at `https://localhost:5001` (or `http://localhost:5000`).  
Swagger UI is available at `https://localhost:5001/swagger`.

### 3. Frontend

```bash
cd client
npm install
ng serve
```

The Angular app starts at `http://localhost:4200`.

> The client is pre-configured to call the API at `http://localhost:4200` CORS origin — no extra configuration needed for local development.

---

## API Endpoints

| Method | Route                     | Description          |
| ------ | ------------------------- | -------------------- |
| GET    | `/api/todolists`          | Get all todo lists   |
| POST   | `/api/todolists`          | Create a todo list   |
| PUT    | `/api/todolists/{id}`     | Update a todo list   |
| DELETE | `/api/todolists/{id}`     | Delete a todo list   |
| GET    | `/api/todoitems/{listId}` | Get items for a list |
| POST   | `/api/todoitems`          | Create a todo item   |
| PUT    | `/api/todoitems/{id}`     | Update a todo item   |
| DELETE | `/api/todoitems/{id}`     | Delete a todo item   |

---

## Running Tests

```bash
# Angular unit tests
cd client
ng test
```
