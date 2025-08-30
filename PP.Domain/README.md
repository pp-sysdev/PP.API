# PP.Domain (Domain Layer)

This layer contains the **core business logic and rules**.  
It should be **independent** of any external framework (no EF, no ASP.NET Core references).

## Responsibilities
- Define domain entities
- Business rules and invariants
- Value objects
- Enums
- Domain services (business logic not belonging to a single entity)

## Typical Folders
- **Entities/** → Core business models (e.g., User, Product, Order)
- **ValueObjects/** → Immutable objects (e.g., Email, Money)
- **Enums/** → Shared enumerations
- **Services/** → Domain services for business logic
