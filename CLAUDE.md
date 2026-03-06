# Claude Standards for .NET Projects

This file provides Claude Code with project conventions, build commands, and workflow
rules that apply across all .NET projects using this submodule.

---

## Project Structure

```
Solution.sln
├── src/
│   ├── ProjectName/
│   │   ├── ProjectName.csproj
│   │   └── ...
│   └── ProjectName.Infrastructure/
│       ├── ProjectName.Infrastructure.csproj
│       └── ...
├── tests/
│   ├── ProjectName.UnitTests/
│   │   ├── ProjectName.UnitTests.csproj
│   │   └── ...
│   └── ProjectName.IntegrationTests/
│       ├── ProjectName.IntegrationTests.csproj
│       └── ...
└── standards/          ← this submodule
```

- `src/` holds all production projects
- `tests/` holds all test projects (suffix `.UnitTests` or `.IntegrationTests`)
- One `.sln` file at the root
- Each project in its own folder matching the assembly name

---

## Build & Run Commands

```bash
# Restore dependencies
dotnet restore

# Build (treat warnings as errors in CI)
dotnet build --no-restore

# Run all tests
dotnet test --no-build

# Run a specific test project
dotnet test tests/ProjectName.UnitTests --no-build

# Publish a project
dotnet publish src/ProjectName -c Release -o ./publish
```

Always run `dotnet build` before `dotnet test` to catch compilation errors first.

---

## Coding Conventions

### Naming
- **Classes, interfaces, records, enums**: `PascalCase`
- **Interfaces**: prefix with `I` (e.g., `IUserService`)
- **Methods and properties**: `PascalCase`
- **Private fields**: `_camelCase` (underscore prefix)
- **Local variables and parameters**: `camelCase`
- **Constants**: `PascalCase` (not `ALL_CAPS`)
- **Async methods**: suffix with `Async` (e.g., `GetUserAsync`)

### C# Style
- Prefer `var` when the type is obvious from the right-hand side
- Use expression-bodied members for single-line getters and simple methods
- Use primary constructors where they reduce boilerplate
- Prefer `record` types for immutable data transfer objects
- Use `required` properties instead of constructor-only initialization where appropriate
- Prefer `is null` / `is not null` over `== null`
- Use `string.IsNullOrWhiteSpace` rather than `string.IsNullOrEmpty` unless empty is intentional
- Use collection expressions (`[item1, item2]`) over `new List<T> { ... }` where possible
- Use `nameof()` instead of string literals for member names

### Architecture
- Separate concerns: domain logic must not reference infrastructure
- Use dependency injection (Microsoft.Extensions.DependencyInjection) throughout
- Register dependencies in a `ServiceCollectionExtensions.cs` per project
- Avoid `static` classes except for pure utilities and extension methods
- Keep controllers/endpoints thin — delegate to services
- Return `Result<T>` or `OneOf` types from services rather than throwing for expected failures

### Error Handling
- Throw exceptions only for unexpected/unrecoverable conditions
- Use `CancellationToken` parameters on all async public methods
- Log at the boundary (don't log and rethrow — pick one)
- Use structured logging with `ILogger<T>` (never `Console.Write`)

### Testing
- Unit test file naming: `ClassNameTests.cs`
- Test method naming: `MethodName_StateUnderTest_ExpectedBehavior`
- Use xUnit as the test framework
- Use FluentAssertions for assertions
- Use NSubstitute for mocking
- Prefer AAA (Arrange / Act / Assert) layout with blank lines separating sections
- Integration tests should use `WebApplicationFactory<T>` for API testing

---

## File & Project Conventions

- One public type per file; filename matches type name
- Namespaces must match folder structure
- Use file-scoped namespaces (`namespace Foo.Bar;`)
- Group `using` directives: System first, then third-party, then project — each group alphabetical
- No unused `using` directives
- XML doc comments (`///`) on all public APIs

---

## Common Workflows

### Adding a new project
1. `dotnet new classlib -n ProjectName -o src/ProjectName`
2. `dotnet sln add src/ProjectName/ProjectName.csproj`
3. Add `<Import Project="../../standards/Directory.Build.props" />` if not inherited

### Adding a NuGet package
```bash
dotnet add src/ProjectName package PackageName
```
Pin versions explicitly; avoid floating version ranges (`*`, `+`).

### Running code analysis
```bash
dotnet build /p:TreatWarningsAsErrors=true
```

---

## What NOT to Do

- Do not commit `bin/`, `obj/`, `.vs/`, or `*.user` files
- Do not use `Thread.Sleep` — use `Task.Delay` with a `CancellationToken`
- Do not use `async void` except in event handlers
- Do not call `.Result` or `.Wait()` on tasks — await them
- Do not suppress analyzer warnings without a code comment explaining why
- Do not use `dynamic` or `object` where a typed alternative exists
- Do not store secrets in `appsettings.json` — use environment variables or secret managers
