# Golang Todo API

RESTful API built with Go, featuring JWT authentication, SQLite integration, middleware, and task management endpoints.

## Features

- User registration and login
- JWT authentication
- CRUD task management
- SQLite database integration
- Middleware protection
- Modular backend architecture
- RESTful API design

## Technologies

- Go (Golang)
- SQLite
- JWT
- HTTP Handlers
- Middleware Architecture

## Project Structure

```bash
cmd/            # Application entry point
internal/
├── auth/       # JWT authentication logic
├── handlers/   # API handlers
├── middleware/ # Request middleware
├── models/     # Data models
└── repository/ # Database layer
docs/           # API documentation/examples
db/             # SQLite database
```

## API Endpoints

### Health

```http
GET /api/health
```

### Authentication

```http
POST /api/auth/register
POST /api/auth/login
```

### Tasks

```http
GET    /api/tasks
POST   /api/tasks
GET    /api/tasks/{id}
PUT    /api/tasks/{id}
DELETE /api/tasks/{id}
PATCH  /api/tasks/{id}/complete
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/golang-todo-api.git
```

Navigate to the project:

```bash
cd golang-todo-api
```

Run the application:

```bash
go run ./cmd
```

Server runs on:

```bash
http://localhost:8080
```

## API Testing

Example requests are available in:

```txt
docs/api.http
```

Compatible with:
- VS Code REST Client
- Thunder Client
- Postman
- Insomnia

## Learning Objectives

This project was developed to practice:

- Backend development in Go
- RESTful API architecture
- JWT authentication
- Middleware implementation
- Database integration
- Clean project organization

## Disclaimer

This project was created for educational purposes.