# MinimalApiSample

A minimal .NET 8 Web API for managing Todo items, using SQLite for storage and ready for Docker deployment.

## Features
- Minimal API with CRUD endpoints for Todo
- SQLite database with Entity Framework Core
- Swagger UI always enabled (even in Docker)
- Dockerfile for easy containerization

## Getting Started

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Docker](https://www.docker.com/products/docker-desktop)

### Run Locally
1. Restore and build:
   ```powershell
   dotnet build
   ```
2. Run the API:
   ```powershell
   dotnet run --project MinimalApiSample
   ```
3. Access API:
   - Swagger UI: http://localhost:5000/swagger
   - Todos endpoint: http://localhost:5000/todos

### Run with Docker
1. Build the Docker image:
   ```powershell
   docker build -t minimalapisample .
   ```
2. Run the container:
   ```powershell
   docker run -d -p 8080:8080 --name minimalapisample minimalapisample
   ```
3. Access API:
   - Swagger UI: http://localhost:8080/swagger
   - Todos endpoint: http://localhost:8080/todos

### API Endpoints
- `GET /todos` - List all todos
- `GET /todos/{id}` - Get a todo by id
- `POST /todos` - Create a new todo
- `PUT /todos/{id}` - Update a todo
- `DELETE /todos/{id}` - Delete a todo

### Database
- Uses SQLite (`todos.db`)
- Database and tables are auto-created/migrated on startup

## Notes
- All migrations are applied automatically at startup (including in Docker)
- Swagger UI is always available for testing and documentation

---

Feel free to fork, modify, and use this as a starting point for your own minimal .NET APIs!
