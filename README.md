# Core.Packages

A collection of essential .NET 9 core packages providing foundational functionality for clean architecture applications.

## Overview

`Core.Packages` is a modular suite of libraries that implements clean architecture principles, providing reusable components for security, persistence, cross-cutting concerns, and application logic.

## Packages

### Core.Security
Comprehensive security and authentication framework.

**Features:**
- JWT-based authentication and token management
- User and role-based access control
- OTP (One-Time Password) authentication support
- Email and OTP authenticators
- Password hashing utilities using industry-standard algorithms
- Claims and principal extensions for authorization

**Key Components:**
- `JwtHelper` - JWT token generation and validation
- `HashingHelper` - Secure password hashing
- `User`, `OperationClaim`, `UserOperationClaim` - Core security entities
- `EmailAuthenticator`, `OtpAuthenticator` - Multi-factor authentication

**Dependencies:**
- System.IdentityModel.Tokens.Jwt
- Microsoft.IdentityModel.Tokens
- Otp.NET

### Core.Persistence
Data access and persistence abstraction layer.

**Features:**
- Generic repository pattern implementation
- Entity Framework Core integration
- UnitOfWork pattern support
- Database context abstraction

### Core.CrossCuttingConcerns
Cross-cutting concerns and aspect-oriented programming utilities.

**Features:**
- Logging infrastructure
- Exception handling
- Validation utilities
- Common exception types

### Core.Application
Application layer with business logic orchestration.

**Features:**
- CQRS pattern support via MediatR
- FluentValidation integration
- Request/Response pipelines
- Business logic handlers

**Dependencies:**
- MediatR (Command Query Responsibility Segregation)
- FluentValidation (Declarative validation)

## Architecture Pattern

These packages implement a **Clean Architecture** approach:

```
Core.Application (High-level policies)
    ↓
Core.Security + Core.CrossCuttingConcerns (Enterprise Business Rules)
    ↓
Core.Persistence (Database/Framework details)
```

## Target Framework

- **.NET 9.0** with implicit usings and nullable reference types enabled

## NuGet Dependencies

| Package | Version | Usage |
|---------|---------|-------|
| MediatR | 14.1.0 | CQRS pattern implementation |
| FluentValidation | 12.1.1 | Fluent validation rules |
| Microsoft.Extensions.Configuration.Binder | 9.0.16 | Configuration binding |
| Microsoft.IdentityModel.Tokens | 8.14.0+ | JWT token handling |
| System.IdentityModel.Tokens.Jwt | 7.7.1+ | JWT claim processing |
| Otp.NET | 1.4.1 | OTP authentication |

## Getting Started

### Using Core.Security

```csharp
// Generate JWT token
var tokenHelper = new JwtHelper(tokenOptions);
var accessToken = tokenHelper.CreateToken(user, operationClaims);

// Hash password
var hashedPassword = HashingHelper.CreateHash(plainPassword);
var verified = HashingHelper.VerifyHash(plainPassword, hashedPassword);
```

### Using Core.Application with MediatR

```csharp
// Define a command
public class CreateUserCommand : IRequest<CreateUserResponse>
{
    public string Email { get; set; }
}

// Handle the command
public class CreateUserCommandHandler : IRequestHandler<CreateUserCommand, CreateUserResponse>
{
    public async Task<CreateUserResponse> Handle(CreateUserCommand request, CancellationToken cancellationToken)
    {
        // Business logic
    }
}
```

## Project Structure

```
Core.Packages/
├── Core.Security/
│   ├── Entities/          # Domain entities
│   ├── Enums/             # Enumeration types
│   ├── Extensions/        # Helper extensions
│   ├── Hashing/           # Password hashing
│   ├── JWT/               # JWT token handling
│   └── OtpAuthenticator/  # OTP implementation
├── Core.Application/
│   ├── Behaviors/         # MediatR pipeline behaviors
│   ├── Features/          # Use cases (CQRS)
│   └── Exceptions/        # Business exceptions
├── Core.Persistence/
│   ├── Contexts/          # EF Core contexts
│   ├── Repositories/      # Generic repositories
│   └── UnitOfWork/        # Unit of Work pattern
└── Core.CrossCuttingConcerns/
    ├── Logging/           # Logging abstraction
    ├── Exceptions/        # Common exceptions
    └── Validation/        # Validation utilities
```

## Building and Testing

### Build
```bash
dotnet build
```

### Run Tests
```bash
dotnet test
```

### Publish NuGet Package
```bash
dotnet pack --configuration Release
dotnet nuget push bin/Release/*.nupkg --api-key <YOUR_API_KEY>
```
