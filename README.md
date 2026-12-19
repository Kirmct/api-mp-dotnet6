# API MP (.NET 6)

Layered REST API built with .NET 6, Entity Framework Core and PostgreSQL. It manages people, products and purchases.

## Endpoints

| Route | Description |
|---|---|
| /api/person | List, get, create, update and delete people |
| /api/product | Create products |

## Architecture

```
Api01.Api           controllers
Api01.Application   services and DTOs
Api01.Domain        entities and repository contracts
Api01.Infra.Data    EF Core context and repositories
Api01.Infra.IoC     dependency injection
```

## How to run

The database password is not stored in the repository: `appsettings.json` uses the placeholder `YOUR_PASSWORD`. Set the real connection string with an environment variable:

```bash
export ConnectionStrings__DefaultConection="Server=127.0.0.1;Port=5433;Database=test;User Id=postgres;Password=<your password>;"
dotnet run --project Api01.Api
```
