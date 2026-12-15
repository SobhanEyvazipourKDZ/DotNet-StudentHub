# DotNet StudentHub

A Student Management System built with **ASP.NET Core MVC, RESTful Web API, Entity Framework Core, and SQL Server**. The application provides student record management through a web interface and REST API, following a layered architecture with repository and service patterns.

## Features

- **Student Management:** Create, view, update, and delete student records.
- **Dashboard:** Overview of student statistics, courses, and recently added students.
- **Search:** Search students by student number, name, email, or course.
- **Sorting & Pagination:** Sort student records and navigate through paginated results.
- **Soft Delete:** Deactivate student records without permanently removing them from the database.
- **Data Validation:** Server-side and client-side validation with duplicate email and student number checks.
- **RESTful API:** CRUD endpoints with appropriate HTTP status codes.
- **API Documentation:** Interactive API documentation using Swagger.
- **Global Exception Handling:** Centralized exception handling middleware.
- **Automated Testing:** Unit tests and API integration tests.

## Technology Stack

| Category            | Technologies                                    |
| ------------------- | ----------------------------------------------- |
| Language            | C#                                              |
| Framework           | .NET 10                                         |
| Backend             | ASP.NET Core MVC, Web API                       |
| ORM                 | Entity Framework Core 10                        |
| Database            | Microsoft SQL Server                            |
| Frontend            | Razor Views, HTML, CSS, Bootstrap 5, JavaScript |
| API Documentation   | Swagger / OpenAPI                               |
| Unit Testing        | xUnit, Moq, FluentAssertions                    |
| Integration Testing | ASP.NET Core MVC Testing, EF Core InMemory      |
| Development Tools   | Visual Studio, Git                              |

## Architecture

The application follows a layered architecture:

```text
DotNet-StudentHub/
│   StudentHub.sln
│   README.md
│
│
├───StudentHub/                     <-- Main web application
│   │   Program.cs
│   │   appsettings.json
│   │   appsettings.Development.json
│   │   StudentHub.csproj
│   │
│   ├───Controllers/
│   │   │   HomeController.cs
│   │   │   StudentsController.cs          <-- MVC (Razor views)
│   │   └───Api/
│   │           StudentsApiController.cs   <-- REST API (JSON)
│   │
│   ├───Data/
│   │   │   ApplicationDbContext.cs
│   │   └───Repositories/
│   │           StudentRepository.cs
│   │
│   ├───Interfaces/
│   │       IStudentRepository.cs
│   │       IStudentService.cs
│   │
│   ├───Services/
│   │       StudentService.cs
│   │
│   ├───Models/
│   │       Student.cs
│   │       ErrorViewModel.cs
│   │
│   ├───ViewModels/
│   │       StudentViewModel.cs
│   │       StudentIndexViewModel.cs
│   │       StudentDto.cs
│   │
│   ├───Middleware/
│   │       GlobalExceptionMiddleware.cs
│   │
│   │
│   ├───Views/
│   │   ├───Home/Index.cshtml
│   │   ├───Students/ (Index, Create, Edit, Details, Delete).cshtml
│   │   └───Shared/ (_Layout, Error, _ValidationScriptsPartial).cshtml
│   │
│   └───wwwroot/css/site.css
│
└───StudentHub.Tests/                <-- xUnit test project
    ├───Services/StudentServiceTests.cs
    ├───Controllers/StudentsControllerTests.cs
    ├───Api/StudentsApiIntegrationTests.cs
    └───CustomWebApplicationFactory.cs
```

The main responsibilities are separated into three layers:

- **Controllers:** Handle HTTP requests, model binding, validation, and responses.
- **Services:** Implement business logic, enforce validation rules, and map entities to DTOs.
- **Repositories:** Handle database operations through Entity Framework Core.

Dependency Injection is used to connect the application layers through interfaces.

## Prerequisites

- .NET 10 SDK
- Microsoft SQL Server (Express, Developer, or another compatible edition)
- Entity Framework Core CLI (`dotnet-ef`)

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/SobhanEyvazipourKDZ/DotNet-StudentHub.git

cd DotNet-StudentHub
```

### 2. Configure the Database Connection

Configure the `DefaultConnection` connection string using User Secrets:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=StudentHubDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true" --project StudentHub/StudentHub.csproj
```

Adjust the connection string according to your SQL Server instance.

### 3. Install Entity Framework Core CLI

If the tool is not already installed:

```bash
dotnet tool install --global dotnet-ef
```

### 4. Create the Initial Migration

The migration files are not included in the repository. Generate the initial migration using:

```bash
dotnet ef migrations add InitialCreate --project StudentHub/StudentHub.csproj --startup-project StudentHub/StudentHub.csproj
```

### 5. Create and Update the Database

Apply the migration to create the database schema:

```bash
dotnet ef database update --project StudentHub/StudentHub.csproj --startup-project StudentHub/StudentHub.csproj
```

### 6. Restore Dependencies

```bash
dotnet restore StudentHub.sln
```

### 7. Run the Application

```bash
dotnet run --project StudentHub/StudentHub.csproj
```

Open the application in your browser using the local URL displayed in the terminal.

Swagger documentation is available at:

```text
/swagger
```

## REST API Endpoints

Base route: `/api/students`

| Method | Endpoint             | Description                  |
| ------ | -------------------- | ---------------------------- |
| GET    | `/api/students`      | Retrieve all active students |
| GET    | `/api/students/{id}` | Retrieve a student by ID     |
| POST   | `/api/students`      | Create a new student         |
| PUT    | `/api/students/{id}` | Update an existing student   |
| DELETE | `/api/students/{id}` | Soft-delete a student        |

### Example Request

```json
{
  "studentNumber": "2026-00099",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "course": "Computer Science",
  "yearLevel": 2
}
```

## Testing

The solution includes unit and integration tests.

Run all tests from the solution root:

```bash
dotnet test StudentHub.sln
```

Test coverage includes:

- **Service Tests:** Business logic, validation, and repository interactions.
- **Controller Tests:** MVC controller behavior and HTTP responses.
- **API Integration Tests:** HTTP requests and responses through the application pipeline using an in-memory database.

# License

This project is distributed under the MIT License.

## Author

**Sobhan Eyvazipour**

- GitHub: [@SobhanEyvazipourKDZ](https://github.com/SobhanEyvazipourKDZ)
