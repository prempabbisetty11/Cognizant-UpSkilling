# Cognizant .NET Full Stack Engineering Learning Repository

This repository contains my completed Cognizant learning work across the
DeepSkilling and UpSkilling tracks. It includes C#, SQL, unit testing, design
patterns, ASP.NET Core Web APIs, Entity Framework Core, microservices, React,
and Git hands-on labs.

## Completed work

| Track | Folder | Topics and deliverables |
| --- | --- | --- |
| DeepSkilling Week 1 | [DeepSkilling/week-1](DeepSkilling/week-1) | C# algorithms and data structures, design patterns, NUnit, Moq, SQL exercises, and reusable .NET class libraries. |
| DeepSkilling Week 2 | [DeepSkilling/week-2](DeepSkilling/week-2) | Retail Inventory application with an ASP.NET Core 8 Web API, EF Core 8, SQLite, migrations, and a React/Vite client. |
| DeepSkilling Week 3 | [DeepSkilling/week-3](DeepSkilling/week-3) | Employee Management ASP.NET Core Web API with EF Core, JWT authentication, role authorization, Swagger, filters, and CORS. |
| DeepSkilling Week 4 | [DeepSkilling/week-4](DeepSkilling/week-4) | Auth and Employee microservices using JWT bearer-token authentication. |
| DeepSkilling Week 5 | [DeepSkilling/week-5](DeepSkilling/week-5) | React hands-on labs 1–10, covering components, JSX, props, state, events, styling, lists, forms, and API-oriented applications. |
| DeepSkilling Week 6 | [DeepSkilling/week-6](DeepSkilling/week-6) | React hands-on labs 11–19, including Git client, testing, data fetching, ticketing, blogging, theming, and event examples. |
| DeepSkilling Week 7 | [DeepSkilling/week-7](DeepSkilling/week-7) | Git hands-on labs: repository setup, staging and commits, `.gitignore`, branching, merging, conflict resolution, cleanup, and remote push. |
| UpSkilling | [UpSkilling](UpSkilling) | C# fundamentals and OOP exercises, SQL Event Portal database work, Bootstrap, jQuery, and the Event Portal final project. |

## Repository structure

```text
.
├── DeepSkilling/
│   ├── week-1/      C#, SQL, testing, algorithms, and design-pattern exercises
│   ├── week-2/      Retail Inventory API and React client
│   ├── week-3/      Employee Management Web API
│   ├── week-4/      JWT-authenticated microservices
│   ├── week-5/      React labs 1–10
│   ├── week-6/      React labs 11–19
│   └── week-7/      Git hands-on labs
└── UpSkilling/
    ├── CSharp/      C# language and OOP exercises
    ├── SQL/         Event Portal database script
    ├── Bootstrap/   Bootstrap practice
    ├── jQuery/      jQuery and PHP practice
    └── Final-Project/
```

## Key projects

### Retail Inventory — Week 2

The project combines an ASP.NET Core 8 / EF Core API with a React + Vite
dashboard. It demonstrates entity relationships, migrations, seed data, CRUD
endpoints, DTOs, LINQ queries, concurrency handling, and batch updates.

```bash
cd DeepSkilling/week-2
dotnet tool restore
dotnet tool run dotnet-ef database update --project RetailInventory.Api/RetailInventory.Api.csproj --startup-project RetailInventory.Api/RetailInventory.Api.csproj --context AppDbContext
dotnet run --project RetailInventory.Api/RetailInventory.Api.csproj
```

In another terminal:

```bash
cd DeepSkilling/week-2/RetailInventory.Client
npm install
npm run dev
```

### Employee Management API — Week 3

This REST API uses EF Core with SQLite and includes JWT authentication,
role-based authorization, Swagger, CORS, DTOs, custom authorization and
exception filters, and Employee/Department/Skill relationships.

```bash
cd DeepSkilling/week-3
dotnet restore
dotnet run --project EmployeeManagement.Api/EmployeeManagement.Api.csproj
```

Open Swagger at `https://localhost:7201/swagger` or
`http://localhost:5208/swagger`.

### JWT Microservices — Week 4

Run the authentication and employee services in separate terminals:

```bash
dotnet run --project DeepSkilling/week-4/AuthService/AuthService.csproj
dotnet run --project DeepSkilling/week-4/EmployeeService/EmployeeService.csproj
```

Use the token issued by `AuthService` to authorize requests in the
`EmployeeService` Swagger UI.

### React hands-on applications — Weeks 5 and 6

Each application is an independent Vite project. To run one, change into its
directory and install dependencies:

```bash
cd DeepSkilling/week-6/React/<application-name>
npm install
npm run dev
```

The Week 6 testing labs also support:

```bash
npm test
```

## Git hands-on work — Week 7

The Week 7 submission documents a complete Git workflow: configure Git,
initialize and publish a repository, ignore generated log files, create and
merge branches, resolve a same-file conflict, clean up merged branches, and
push to a remote repository.

See the full commands and sample artifacts in
[DeepSkilling/week-7/README.md](DeepSkilling/week-7/README.md).

## Technologies covered

- C#, .NET, ASP.NET Core 8, Web API, and microservices
- Entity Framework Core 8, SQLite, migrations, LINQ, and REST APIs
- JWT authentication, authorization, Swagger/OpenAPI, CORS, and filters
- React, Vite, JSX, state, props, events, forms, styling, and Vitest
- NUnit, Moq, unit testing, algorithms, and design patterns
- SQL, stored procedures, functions, views, triggers, cursors, and indexes
- Git, GitHub, branching, merging, conflict resolution, and `.gitignore`
- HTML, Bootstrap, jQuery, and PHP

## Notes

- Each weekly folder contains its own README where additional setup or usage
  information is required.
- Install the required .NET SDK and Node.js/npm before running the respective
  projects.
- Build outputs, installed dependencies, IDE files, and local environment files
  are excluded through [.gitignore](.gitignore).
