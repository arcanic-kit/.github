# Arcanic Kit

### Building blocks for Clean Architecture in .NET
**Build cleaner, scalable, and maintainable applications with ease.**

📖 **Documentation, guides and templates: [arcanic-kit.com](https://arcanic-kit.com)**

## 🔮 About Arcanic Kit

**Arcanic Kit** is a set of small, focused, open-source libraries for the application, API and persistence layers of .NET applications that follow **Clean Architecture**, **Domain-Driven Design (DDD)** and **CQRS**.

We believe that robust architecture shouldn't require boilerplate overload. Each library solves one problem, has a small public API, and can be adopted on its own, but they fit together: an endpoint receives the request, a validator checks it, a command handler loads and saves the aggregate through a repository and returns a `Result`, and the endpoint turns that result into the right HTTP response. Whether you are building a microservice or a modular monolith, Arcanic Kit provides the building blocks to do it right.

## 🚀 The Libraries

The current versions target **.NET 10** and **.NET 11**. Install only what you need. What changed in each release is in the [release notes](https://arcanic-kit.com/docs/versioning/).

| Library | Latest | Description |
| :--- | :--- | :--- |
| **[`Arcanic.Mediator`](https://github.com/arcanic-kit/Mediator)** | [![Arcanic.Mediator on NuGet](https://img.shields.io/nuget/v/Arcanic.Mediator?label=&color=512BD4)](https://www.nuget.org/packages/Arcanic.Mediator) | A fast, modular **mediator** for commands, queries and events, with pipeline behaviors, pre/post handlers and OpenTelemetry tracing. |
| **[`Arcanic.Result`](https://github.com/arcanic-kit/Result)** | [![Arcanic.Result on NuGet](https://img.shields.io/nuget/v/Arcanic.Result?label=&color=512BD4)](https://www.nuget.org/packages/Arcanic.Result) | A functional approach to error handling. Replace exceptions with a robust **Result pattern** to handle success, failure, and validation states explicitly. |
| **[`Arcanic.FluentValidation`](https://github.com/arcanic-kit/FluentValidation)** | [![Arcanic.FluentValidation on NuGet](https://img.shields.io/nuget/v/Arcanic.FluentValidation?label=&color=512BD4)](https://www.nuget.org/packages/Arcanic.FluentValidation) | Strongly-typed **validation rules** written as fluent C#, with nullable-aware APIs, DI registration and test helpers. Same API as FluentValidation, so migrating is mostly a `using` change. |
| **[`Arcanic.Endpoints`](https://github.com/arcanic-kit/Endpoints)** | [![Arcanic.Endpoints on NuGet](https://img.shields.io/nuget/v/Arcanic.Endpoints?label=&color=512BD4)](https://www.nuget.org/packages/Arcanic.Endpoints) | The **REPR pattern** (Request, Endpoint, Response) for **Minimal APIs**: one class per endpoint, with groups, binding, validation, `Result` responses, OpenTelemetry and OpenAPI built in. |
| **[`Arcanic.Repository`](https://github.com/arcanic-kit/Repository)** | [![Arcanic.Repository on NuGet](https://img.shields.io/nuget/v/Arcanic.Repository?label=&color=512BD4)](https://www.nuget.org/packages/Arcanic.Repository) | The **repository and unit of work** patterns for aggregate roots, on **Entity Framework Core**, **Dapper**, or both, with a dependency-free domain layer and OpenTelemetry tracing. |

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

Build with Arcanic Kit in **[Claude Code](https://code.claude.com)**. The [plugins](https://github.com/arcanic-kit/arcanic-claude-plugins) teach Claude how the kit is meant to be used: ask for a feature and it writes the endpoint, validator, command or query, `Result`, repository and unit of work in your project's own architecture, then builds and runs the tests.

| Plugin | What it adds |
| :--- | :--- |
| ✨ **`arcanic`** | Add a use case (`/arcanic:add-feature`), start a Web API from a template (`/arcanic:new-project`), and review changes against the kit's conventions with the `arcanic-reviewer` agent. Installs the five plugins below |
| 🧭 **`arcanic-mediator`** | Commands, queries, events and pipeline behaviors, and a step-by-step migration from MediatR |
| ✅ **`arcanic-result`** | `Result` and typed errors instead of exceptions for expected failures |
| 🛡️ **`arcanic-fluentvalidation`** | Validators and their tests, and a migration from FluentValidation |
| 🔌 **`arcanic-endpoints`** | REPR endpoints, groups, binding and responses on Minimal APIs |
| 🗄️ **`arcanic-repository`** | Repositories and the unit of work on Entity Framework Core or Dapper |

```
/plugin marketplace add arcanic-kit/arcanic-claude-plugins
/plugin install arcanic@arcanic-kit
```

Using one library? Install its plugin alone, such as `arcanic-result@arcanic-kit`. Every template offers the plugins as soon as you open it in Claude Code, and a project's own `AGENTS.md` or `CLAUDE.md` wins over their defaults. More on [arcanic-kit.com](https://arcanic-kit.com/docs/claude-code/).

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
