# PP.Utilities (Shared Utilities Layer)

This layer contains **cross-cutting concerns** and **helper classes** that can be used across all other layers.  
It must not contain business logic. Instead, it provides reusable support functions.

## Responsibilities
- Helper classes and common utilities
- Extensions (string, date, collection, etc.)
- Constants and configuration helpers
- Logging utilities (if not tied to a specific infra)
- Common result wrapper classes (e.g., `ServiceResult<T>`)

## Typical Folders
- **Extensions/** → Extension methods (e.g., `StringExtensions`, `DateTimeExtensions`)
- **Helpers/** → Utility classes (e.g., `PasswordHasher`, `JwtHelper`)
- **Constants/** → Application-wide constants
- **Results/** → Standardized response/result wrappers

⚠️ The Utilities layer should remain **lightweight** and not depend on other layers.  
Instead, it should be referenced by other layers where needed.
