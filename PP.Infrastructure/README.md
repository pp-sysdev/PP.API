# PP.Infrastructure (Infrastructure Layer)

This layer implements external concerns like database, logging, file storage, and external APIs.  
It provides the **actual implementation** of the contracts defined in the Application layer.

## Responsibilities
- Entity Framework Core models (EF-generated entities)
- EF DbContext and database migrations
- Repository implementations
- Third-party service integrations (e.g., SMTP, Payment Gateway)
- File system, caching, logging, etc.

## Typical Folders
- **Persistence/**
  - EF entities
  - DbContext
  - Repository implementations
- **Configurations/** → EF model configurations (Fluent API)
- **Services/** → External service integrations
- **Migrations/** → Database migrations

⚠️ EF Entities (`UserEf`, `ProductEf`, etc.) stay here,  
while Domain Entities (`User`, `Product`) belong to the Domain layer.
