---
applyTo: "src/**/*.cs,src/**/*.csproj,**/*.props"
---

# .NET Guidelines

## Purpose

Rules for the C# services and shared libraries. Compiler warnings and formatting already fail CI, so focus on what a green build does not prove.

## Correctness

- Do not hide nullable or analyzer warnings with a new `!`, `#pragma warning disable` or `<NoWarn>`; fix the cause.
- Do not block on async code: no `.Result`, `.Wait()`, `async void`, or `Task.Run` around synchronous IO.
- Keep forwarding a `CancellationToken` that a method receives.
- An EF Core model change in `Garage.ApiModel/Data/Models` needs a migration in `Garage.ApiModel/Migrations`, and `Garage.Shared/Data/winners.json` must still seed it.

## API Endpoints

- Return DTOs from `Garage.Shared`, never EF entities. Map entities with the Mapperly mapper in `Mappers/`.
- Give public endpoints OpenAPI metadata: name, summary, description, `Produces` and tags.
- Consider Redis caching for read-heavy data.

## Telemetry

- Start a span from the class's `ActivitySource` for each new unit of work, and set its status on success and failure, as `WinnersService` does.
- Record metrics through `Telemetry/ApiMetrics.cs`.
- Use message templates in `ILogger` calls, not interpolation.

```csharp
// Avoid
logger.LogInformation($"Loaded {count} winners");

// Prefer
logger.LogInformation("Loaded {Count} winners", count);
```

## Shared Code

- `Garage.ServiceDefaults` is meant for every .NET service. Check that a change there is safe for all of them, including the OpenFeature providers in `Providers/`.
