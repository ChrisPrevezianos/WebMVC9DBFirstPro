# WebMVC9DBFirstPro

An ASP.NET Core MVC web application developed in C# using a Database-First approach.

This project was created for educational purposes and focuses on building server-side web applications with MVC architecture, SQL Server integration, layered application design, configuration management, and application logging.

---

## Tech Stack

* C#
* .NET
* ASP.NET Core MVC
* Razor Views
* SQL Server
* Database-First approach
* Serilog

---

## Features

* ASP.NET Core MVC architecture
* Database-First workflow
* CRUD operations for application entities
* Layered application design
* Repository and Service pattern
* DTO-based data transfer
* Centralized exception handling
* Environment-based configuration
* Structured logging with Serilog
* Server-side rendering with Razor Views

---

## Architecture

The application follows a layered architecture:

```text
Views
   ↓
Controllers
   ↓
Services
   ↓
Repositories
   ↓
Data / Database
```

Supporting layers:

* **DTO** → Data transfer between layers
* **Security** → Security-related functionality
* **Core** → Shared application functionality
* **Exceptions** → Centralized error handling
* **Configuration** → Application configuration

---

## Project Structure

```text
WebMVC9DBFirstPro
│
├── Configuration/
├── Controllers/
├── Core/
├── Data/
├── DTO/
├── Exceptions/
├── Logs/
├── Models/
├── Repositories/
├── Resources/
├── Security/
├── Services/
├── Views/
│   ├── Home/
│   ├── Shared/
│   ├── Teacher/
│   └── User/
├── appsettings.json
├── appsettings.Development.json
├── Program.cs
└── WebMVC9DBFirstPro.csproj
```

Folder responsibilities:

* **Controllers/** → Handle requests and application flow
* **Services/** → Business logic layer
* **Repositories/** → Data access layer
* **Models/** → Application and database models
* **DTO/** → Data transfer objects
* **Views/** → Razor Views grouped by feature
* **Security/** → Security-related functionality
* **Exceptions/** → Centralized exception handling
* **Data/** → Database access and persistence
* **Configuration/** → Application configuration
* **Resources/** → Application resources
* **Logs/** → Serilog generated logs

---

## Prerequisites

Before running the project, install:

* .NET SDK
* Visual Studio 2026 (recommended)
* SQL Server / SQL Server Express

Verify installation:

```bash
dotnet --version
```

---

## Configuration

Application settings are managed through:

```text
appsettings.json
appsettings.Development.json
```

The development environment includes:

* SQL Server connection configuration
* Environment-specific settings
* Logging configuration

Update the connection string before running locally if required.

---

## Run Locally

Restore dependencies:

```bash
dotnet restore
```

Build the application:

```bash
dotnet build
```

Run the application:

```bash
dotnet run
```

After startup, open the generated local URL in your browser.

---

## Logging

Serilog is configured for:

* Console logging
* Daily rolling log files
* Structured log formatting
* Log retention management

Log files are stored in:

```text
Logs/logs.txt
```

---

## Educational Purpose

This project was created for practice and learning in:

* ASP.NET Core MVC
* Database-First development
* SQL Server integration
* Repository and Service architecture
* Configuration management
* Logging with Serilog
* Server-side web application development