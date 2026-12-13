# Arcanic Kit

### Building blocks for Clean Architecture in .NET
**Build cleaner, scalable, and maintainable applications with ease.**

📖 **Documentation, guides and a live playground: [arcanic.io](https://arcanic.io)**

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

<!-- ### 🛠️ Project Templates

Don't start from scratch. We provide `dotnet new` templates pre-configured with Arcanic best practices.

- **`Arcanic.CleanArch.Template`**: A full Clean Architecture solution structure (Domain, Application, Infrastructure, API).
- **`Arcanic.ModularMonolith.Template`**: A setup designed for modular systems with clear boundary separation.

---

## ⚡ Quick Start

Install the templates to spin up a new project instantly:

```bash
dotnet new install Arcanic.Templates
mkdir MyNewProject
cd MyNewProject
dotnet new arcanic-clean -n MyNewProject -->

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
