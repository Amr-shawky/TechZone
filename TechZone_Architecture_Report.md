# TechZone API: Technical Architecture Report

## 1. Overall Architecture

This project follows a modern, clean architecture that emphasizes separation of concerns, scalability, and maintainability. It is built on ASP.NET Core and leverages several best-practice patterns and libraries to achieve a robust and well-structured application.

The core architectural patterns and principles at play are:

- **Command Query Responsibility Segregation (CQRS):** The application separates read (query) and write (command) operations, allowing for more focused and optimized logic for each. This is achieved using the **MediatR** library.
- **Minimal APIs:** Instead of traditional controllers, the project uses minimal APIs to define endpoints. This approach is more lightweight and allows for a more functional and concise way of defining API routes and handlers.
- **Feature-Based Organization:** The code is organized by feature (e.g., "Profile," "Laptops"), which keeps related code together and makes it easier to navigate and maintain the codebase. Each feature folder contains its own commands, queries, DTOs, and endpoints.
- **Repository and Unit of Work Patterns:** The data access layer is abstracted using the Repository and Unit of Work patterns, which provides a clean and testable way to interact with the database.

The project is structured into the following main directories:

- `TechZone.Api`: The main API project, containing the application's entry point, feature implementations, and infrastructure services.
- `TechZone.Core`: (Currently minimal) Intended for core domain entities and business logic that are independent of any specific framework or technology.
- `TechZone.EF`: (Currently minimal) Intended for Entity Framework Core-related configurations and migrations.

## 2. CQRS Implementation with MediatR

The project uses the MediatR library to implement the CQRS pattern. This is a key architectural choice that provides a clean and decoupled way to handle application logic.

### Commands and Queries

- **Commands:** Represent an intent to change the state of the application (e.g., `CreateLaptopCommand`, `UpdateUserProfileCommand`). They are defined as records that implement the `IRequest` interface from MediatR.
- **Queries:** Represent a request for data (e.g., `GetProfileQuery`, `GetAllLaptopsQuery`). They are also defined as records that implement `IRequest<T>`, where `T` is the expected response type.

Each command and query has a corresponding **handler** that contains the logic to process the request. The handlers are registered with the dependency injection container and are resolved by MediatR at runtime.

### Example: GetUserProfile Feature

Let's examine the `GetUserProfile` feature to understand how CQRS is implemented in practice.

- **Query:** `TechZone.Api/Features/Profile/GetUserProfile/Queries/GetProfileQuery.cs` defines the `GetProfileQuery` record, which is an `IRequest<ServiceResponse<ProfileDto>>`. This indicates that the query will return a `ServiceResponse` containing a `ProfileDto`.

  ```csharp
  public record GetProfileQuery : IRequest<ServiceResponse<ProfileDto>>;
  ```

- **Handler:** The `GetProfileQueryHandler` is responsible for processing the `GetProfileQuery`. It is injected with dependencies such as `UserManager`, `ILogger`, and `IHttpContextAccessor`. The `Handle` method contains the logic to retrieve the user's profile from the database and map it to a `ProfileDto`.

  ```csharp
  public class GetProfileQueryHandler : IRequestHandler<GetProfileQuery, ServiceResponse<ProfileDto>>
  {
      // ... constructor and dependencies ...

      public async Task<ServiceResponse<ProfileDto>> Handle(GetProfileQuery request, CancellationToken cancellationToken)
      {
          // ... logic to retrieve user profile ...
      }
  }
  ```

This separation of concerns makes the code more organized, testable, and easier to reason about.

## 3. Minimal APIs and Endpoint Mapping

The project uses minimal APIs to define its endpoints, which are defined in the `Program.cs` file and mapped to their respective handlers. Each feature has an `Endpoint` class that contains an extension method to map the feature's routes.

### Endpoint Definition

- **Endpoint Class:** For each feature, there is an `Endpoint` class (e.g., `GetProfileEndpoint.cs`) that contains an extension method (e.g., `MapProfileEndpoint`). This method is responsible for mapping the feature's routes to their corresponding handlers.

  ```csharp
  public static class GetProfileEndpoint
  {
      public static void MapProfileEndpoint(this WebApplication app)
      {
          app.MapGet("/api/profile", async (IMediator mediator) =>
          {
              var result = await mediator.Send(new Queries.GetProfileQuery());
              return result;
          })
          .RequireAuthorization()
          .WithName("get")
          .WithTags("Profile");
      }
  }
  ```

- **Program.cs:** In the `Program.cs` file, these extension methods are called to register all the application's endpoints.

  ```csharp
  // ... in Program.cs ...
  app.MapProfileEndpoint();
  // ... other endpoint mappings ...
  ```

This approach keeps the endpoint definitions clean and organized, and it allows for a more functional and declarative style of programming.

## 4. Data Transfer Objects (DTOs)

DTOs are used extensively throughout the application to transfer data between different layers. They serve several important purposes:

- **Decoupling:** DTOs decouple the application's internal domain models from the data that is exposed to the client. This allows the domain models to evolve independently of the API contract.
- **Security:** DTOs can be used to control which data is exposed to the client, preventing sensitive information from being accidentally leaked.
- **Validation:** DTOs can be used to validate incoming data, ensuring that it is in the correct format before it is processed by the application.

### DTO Types

- **Command DTOs:** Used to carry data for command operations (e.g., `CreateLaptopDto`, `UpdateUserProfileDto`).
- **Query DTOs:** Used to carry data for query operations (e.g., `GetLaptopsQueryDto`).
- **View Models (Response DTOs):** Used to shape the data that is returned to the client (e.g., `ProfileDto`, `LaptopResponseDto`).

## 5. Data Access Layer

The data access layer is built on Entity Framework Core and follows the Repository and Unit of Work patterns.

### Entity Framework Core

- **DbContext:** The `ApplicationDbContext` class is the main DbContext for the application. It is configured in `Program.cs` to use a PostgreSQL database.
- **Migrations:** Entity Framework Core's migration feature is used to manage database schema changes.

### Repository and Unit of Work

- **Generic Repository:** A generic `BaseRepository<T>` is used to provide common data access operations (e.g., `GetByIdAsync`, `GetAllAsync`, `AddAsync`).
- **Unit of Work:** The `UnitOfWork` class is used to manage transactions and coordinate the work of multiple repositories. It ensures that all database operations within a single business transaction are either committed or rolled back as a single unit.

This layered approach to data access provides a clean and testable way to interact with the database, and it helps to keep the application's business logic separate from the data access code.

## 6. Authentication and Authorization

The project uses ASP.NET Core Identity for user management and security.

- **Identity Configuration:** ASP.NET Core Identity is configured in `Program.cs` to use the `ApplicationUser` entity as the user model.
- **JWT Authentication:** The application uses JSON Web Tokens (JWT) for authentication. The JWT configuration is also done in `Program.cs`.
- **Authorization Policies:** Authorization policies are used to restrict access to certain endpoints based on the user's role (e.g., "AdminOnly," "UserOrAdmin").

## 7. Cross-Cutting Concerns

The project handles several cross-cutting concerns in a clean and consistent way.

- **Logging:** **Serilog** is used for structured logging. It is configured in `Program.cs` to log to the console and to a file.
- **Object Mapping:** **Mapster** is used for object-to-object mapping. It is configured in `Program.cs` to scan the executing assembly for mapping configurations.
- **API Documentation:** **Swagger** (via Swashbuckle) is used to generate API documentation. The Swagger configuration in `Program.cs` includes support for JWT authentication.

This comprehensive and well-structured architecture makes the project a great blueprint for building modern, scalable, and maintainable .NET applications.
