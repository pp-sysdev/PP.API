# PP.Application (Application Layer)

This layer contains the business logic orchestration of the system.  
It acts as the "glue" between API and Domain/Infrastructure.

## Responsibilities
- Application services (use cases, workflows)
- Input/Output DTOs (from API to Application and back)
- Validators (e.g., FluentValidation)
- Application-specific exceptions
- Interfaces for repositories/services

## Typical Folders
- **DTOs/** → Request/Response models for API communication
- **Services/** → Application services orchestrating use cases
- **Validators/** → Input validation (e.g., LoginRequestValidator)
- **Exceptions/** → Custom exceptions for business rules
- **Interfaces/** → Contracts (e.g., `IUserRepository`)
- **Models/** → Internal models (not DTOs or Domain entities)

⚠️ Note: The Application layer does not talk directly to the database.  
It depends only on abstractions (`IRepository` interfaces), which are implemented in Infrastructure.
