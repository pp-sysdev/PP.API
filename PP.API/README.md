# PP.API (Presentation Layer)

This is the entry point of the application. It exposes the REST API to the outside world.

## Responsibilities
- Configure application startup (`Program.cs`)
- Register middleware (authentication, logging, exception handling, etc.)
- Define API controllers and endpoints
- Input/Output handling (DTOs are used here, not domain entities)
- Swagger / API documentation

## Typical Folders
- **Controllers/** → REST endpoints
- **Middlewares/** → Global error handling, logging, etc.
- **Filters/** → Action filters, validation filters
- **Extensions/** → Extension methods for service registration
