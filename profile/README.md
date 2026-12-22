# Arcanic Kit

### Building blocks for Clean Architecture in .NET
**Build cleaner, scalable, and maintainable applications with ease.**

📖 **Documentation, guides and templates: [arcanic-kit.com](https://arcanic-kit.com)**

## 🔮 About Arcanic Kit

**Arcanic Kit** is a set of small, focused, open-source libraries for the application, API and persistence layers of .NET applications that follow **Clean Architecture**, **Domain-Driven Design (DDD)** and **CQRS**.

We believe that robust architecture shouldn't require boilerplate overload. Each library solves one problem, has a small public API, and can be adopted on its own, but they fit together: an endpoint receives the request, a validator checks it, a command handler loads and saves the aggregate through a repository and returns a `Result`, and the endpoint turns that result into the right HTTP response. Whether you are building a microservice or a modular monolith, Arcanic Kit provides the building blocks to do it right.

## 🚀 The Libraries

The current versions target **.NET 10** and **.NET 11**. Install only what you need.

| Library | Description |
| :--- | :--- |
| **[`Arcanic.Mediator`](https://github.com/arcanic-kit/Mediator)** | A fast, modular **mediator** for commands, queries and events, with pipeline behaviors, pre/post handlers and OpenTelemetry tracing. |
| **[`Arcanic.Result`](https://github.com/arcanic-kit/Result)** | A functional approach to error handling. Replace exceptions with a robust **Result pattern** to handle success, failure, and validation states explicitly. |
| **[`Arcanic.FluentValidation`](https://github.com/arcanic-kit/FluentValidation)** | Strongly-typed **validation rules** written as fluent C#, with nullable-aware APIs, DI registration and test helpers. Same API as FluentValidation, so migrating is mostly a `using` change. |
| **[`Arcanic.Endpoints`](https://github.com/arcanic-kit/Endpoints)** | The **REPR pattern** (Request, Endpoint, Response) for **Minimal APIs**: one class per endpoint, with groups, binding, validation, `Result` responses, OpenTelemetry and OpenAPI built in. |
| **[`Arcanic.Repository`](https://github.com/arcanic-kit/Repository)** | The **repository and unit of work** patterns for aggregate roots, on **Entity Framework Core**, **Dapper**, or both, with a dependency-free domain layer and OpenTelemetry tracing. |

```bash
dotnet add package Arcanic.Mediator.Command
dotnet add package Arcanic.Result
dotnet add package Arcanic.FluentValidation
dotnet add package Arcanic.Endpoints
dotnet add package Arcanic.Repository.EntityFrameworkCore
```

## 🛠️ Templates

Don't start from scratch. **[Templates](https://github.com/arcanic-kit/Templates)** holds complete, runnable .NET 11 solutions built with every library of the kit: the same online shop API in three architectures, so you can compare them file by file, then copy a folder to start your project.

| Template | Organized by | Best for |
| :--- | :--- | :--- |
| 🏛️ **[Clean Architecture](https://github.com/arcanic-kit/Templates/tree/main/templates/clean-architecture)** | Technical layer: Domain, Application, Infrastructure, WebApi | Rich business rules that must stay independent of the database and the web framework |
| 🍰 **[Vertical Slice](https://github.com/arcanic-kit/Templates/tree/main/templates/vertical-slice)** | Feature: each use case is one file, from its endpoint to its data access | A small or medium API where features change independently |
| 🧱 **[Modular Monolith](https://github.com/arcanic-kit/Templates/tree/main/templates/modular-monolith)** | Business module, then feature: modules talk only through contracts | A larger system, several teams, or modules that may become services |

Every template runs with nothing but the .NET SDK (SQLite, no Docker), shows its traces in the Aspire dashboard, and ships with unit tests and an `AGENTS.md` for AI coding agents. Compare their pros and cons on [arcanic-kit.com](https://arcanic-kit.com/docs/templates).

```bash
git clone https://github.com/arcanic-kit/Templates.git
cd Templates/templates/vertical-slice
dotnet run --project aspire/VerticalSlice.AppHost
```

## 🤖 Claude Code plugins

Build with Arcanic Kit in **[Claude Code](https://code.claude.com)**. The [`arcanic` plugin](https://github.com/arcanic-kit/claude-plugins) adds features the kit's way (endpoint, validator, command or query, `Result`, repository and unit of work) in your project's architecture. It can also start a project from a template, and migrate a codebase from MediatR or FluentValidation.

```
/plugin marketplace add arcanic-kit/claude-plugins
/plugin install arcanic@arcanic-kit
```

`arcanic` installs one plugin per library with it (`arcanic-mediator`, `arcanic-result`, `arcanic-fluentvalidation`, `arcanic-endpoints`, `arcanic-repository`), and each can be installed alone. Every template offers them when you open it in Claude Code. More on [arcanic-kit.com](https://arcanic-kit.com/docs/claude-code).

## 🎯 Philosophy

- **Developer Experience First:** APIs should be intuitive and discoverable.
- **Zero Bloat:** Minimal external dependencies, and interface-only `*.Abstractions` packages for your inner layers.
- **Standard Compliant:** Built on the modern .NET ecosystem: dependency injection, Minimal APIs, OpenTelemetry.
- **Testable:** Every component is designed with unit testing in mind.

## 🤝 Contributing

We welcome contributions! Questions and ideas go to [GitHub Discussions](https://github.com/arcanic-kit/mediator/discussions); bug reports and feature requests go to the issues of each library's repository.

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📄 License

Arcanic Kit is open-source software licensed under the MIT License.
