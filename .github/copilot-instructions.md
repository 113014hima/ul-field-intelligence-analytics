# GitHub Copilot Instructions for UL Reference Repository

This repository serves as the **Reference Repository** for Underwriters Labs (UL) organization, demonstrating best practices and standards for how UL repositories should be configured and structured. These instructions will help GitHub Copilot provide more relevant and helpful assistance when working on this repository and similar UL projects.

## Repository Purpose & Context

This is a template repository that showcases UL's GitHub Standards and serves as a reference implementation for:
- Repository structure and organization
- CI/CD pipeline configuration
- Code quality standards and tools
- Testing practices and coverage requirements
- Development workflow best practices

## Technology Stack

This repository uses the following technologies and tools:

### Core Technologies
- **.NET 8.0** - Target framework
- **ASP.NET Core** - Web API framework with minimal APIs and controllers
- **C#** - Primary programming language with nullable reference types enabled
- **xUnit** - Testing framework for unit tests

### Development Tools & Standards
- **StyleCop Analyzers** - Code style and consistency enforcement
- **EditorConfig** - Consistent editor settings across the team
- **GitHub Actions** - CI/CD pipeline automation
- **Code Coverage** - XPlat Code Coverage with ReportGenerator
- **Dependabot** - Automated dependency updates

## Code Standards & Quality Requirements

### Code Style & Formatting
- Follow **StyleCop** rules as defined in `stylecop.json`
- Use **EditorConfig** settings for consistent formatting
- **4-space indentation** (no tabs)
- **Block-scoped namespaces** preferred
- **No documentation required** for internal/private elements
- **Primary constructors** not preferred (use traditional constructors)

### Code Quality Gates
- All code must pass `dotnet format --verify-no-changes`
- Code must build without warnings in Release configuration
- All tests must pass
- Code coverage comparison is enforced between PR and main branch

### Naming Conventions
- **Pascal Case** for types, methods, properties
- **Interfaces** must begin with 'I' (e.g., `IWeatherService`)
- **Namespace** follows project structure: `UL.Reference.Application.*`

## Development Workflow

### Building and Testing
```bash
# Restore dependencies
dotnet restore UL.Reference.Application.sln

# Check code formatting (required for CI)
dotnet format UL.Reference.Application.sln --verify-no-changes

# Build solution
dotnet build UL.Reference.Application.sln --configuration Release

# Run tests with coverage
dotnet test UL.Reference.Application.sln --collect:"XPlat Code Coverage"
```

### CI/CD Pipeline Expectations
The CI pipeline includes these mandatory checks:
1. **Format Verification** - Code must be properly formatted
2. **Build** - Must compile without errors in Release mode
3. **Test Execution** - All tests must pass
4. **Code Coverage** - Coverage reports are generated and compared
5. **Test Reporting** - Results published as artifacts

## Project Structure & Architecture

### Solution Structure
```
UL.Reference.Application.sln
├── src/
│   └── UL.Reference.Application/     # Main web API project
├── tests/
│   └── UL.Reference.Application.Tests/  # Unit tests
└── ci/                               # CI/CD configuration files
```

### Architecture Patterns
- **Controller-based Web API** with `[ApiController]` attribute
- **Dependency Injection** using built-in .NET DI container
- **Minimal configuration** in `Program.cs` with top-level statements
- **Logging** using `ILogger<T>` interface
- **Standard HTTP verbs** and RESTful conventions

## Testing Standards

### Testing Framework & Conventions
- Use **xUnit** for all unit tests
- Follow **AAA pattern** (Arrange, Act, Assert)
- Test class naming: `{ClassUnderTest}Tests`
- Test method naming: `Test_{what_is_being_tested}`

### Example Test Structure
```csharp
public class WeatherForecastControllerTests
{
    [Fact]
    public void Test_Get_ReturnsWeatherForecasts()
    {
        // Arrange
        var logger = Mock.Of&gt;();
        var controller = new WeatherForecastController(logger);
        
        // Act
        var result = controller.Get();
        
        // Assert
        Assert.NotNull(result);
        Assert.Equal(5, result.Count());
    }
}
```

## UL-Specific Guidelines

### Repository Standards
- Follow the patterns established in this reference repository
- Include comprehensive CI/CD pipeline with coverage reporting
- Use Dependabot for automated dependency updates
- Maintain proper `.editorconfig` and `stylecop.json` configurations

### Naming & Organization
- Project names follow pattern: `UL.{Domain}.{Application}`
- Solution file should match primary project name
- Use folder structure: `src/`, `tests/`, with CI files in solution items

### Security & Quality
- Enable nullable reference types
- Use implicit usings when appropriate
- Implement proper error handling and logging
- Follow secure coding practices

## GitHub Actions & CI/CD

### Workflow Features
- **Pull Request validation** - Full CI pipeline on PRs
- **Code coverage comparison** - Compares PR coverage against main branch
- **Artifact publishing** - Coverage reports and test results
- **Multi-stage pipeline** - Separate build validation for PR and main branch

### Required Secrets
- `PACKAGE_READ_TOKEN` - For accessing UL's private NuGet packages
- `GITHUB_TOKEN` - For PR comments and artifact uploads (automatically provided)

## When Contributing Code

### Before Submitting PRs
1. Ensure code follows StyleCop rules and EditorConfig settings
2. Run `dotnet format` to fix any formatting issues
3. Add appropriate unit tests for new functionality
4. Verify all tests pass locally
5. Check that build succeeds in Release configuration

### Code Review Considerations
- Follow established patterns in the codebase
- Maintain or improve code coverage
- Ensure proper error handling and logging
- Use dependency injection appropriately
- Follow UL naming conventions

---

## Maintaining These Instructions

**Important:** As this reference repository evolves and new standards or patterns are adopted, please update these Copilot instructions to reflect the changes. This ensures that GitHub Copilot continues to provide relevant and accurate assistance to developers working on UL repositories.

When making updates to project structure, technology stack, coding standards, or development workflow, remember to update this file accordingly.