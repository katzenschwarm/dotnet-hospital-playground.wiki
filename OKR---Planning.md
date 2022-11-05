# Objectives
1. Support additional language for experience
2. Improve architecture & patterns usage
3. Languages difference & patterns reuse between languages
4. Architectural preparation for serious business

# Plan
- Work on .Net Developer path, based on the "Hospital" project

# Sessions
* 15 Oct / Architecture Introduction
* 23 Oct / .Net Introduction
  - Tasks [TPL SDK](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-parallel-library-tpl)
  - GC [GC Overview](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/)
* 29 Oct / Asp.Net Core Basics, Entity Framework Basics
  - Read [Asp.Net Core Start Guide](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-7.0&tabs=visual-studio)
  - REST API
  - Middlewares
  - Filters & Attributes
  - App Settings & Configuration
  - Authentication
  - Swagger
  - EF Code First + Migrations + DbContext
* 5 Nov / Asp.Net Core Basics, EF Basics
  1. Setup DI
  2. Setup AutoMapper
  3. App Settings & Configuration
  4. Middlewares + Filters & Attributes
  5. REST API (Controllers + Versions + Responses)
  6. Setup authentication & Authorization

  Homework:
  1. Cleanup entities + split by services, repositories, controllers
  2. Try make Migrations in separate project (home work?)

  EF:
  - `dotnet ef migrations add InitialCreate --project HMS.WebApi`
  - `dotnet ef database update --project HMS.WebApi`

* 12 Nov / Asp.Net Core Basics, EF Basics
  1. @muha2399 -> prepare Entities
  2. App Settings & Configuration
  3. Middlewares + Filters & Attributes
  4. REST API (Controllers + Versions + Responses)
  5. Setup authentication & Authorization