# Contributing to Arcanic Kit

Thanks for helping! These guidelines apply to every library of the kit, unless the library's own repository says otherwise.

## Questions, bugs and ideas

- **Questions and ideas:** [GitHub Discussions](https://github.com/arcanic-kit/mediator/discussions).
- **Bugs and feature requests:** an issue in the repository of the library concerned. For a bug, include the package version, the .NET version, and the smallest code that reproduces it.
- **Security vulnerabilities:** never in a public issue. See [SECURITY.md](SECURITY.md).

For a large change, open an issue or a discussion first, so we can agree on the approach before you spend time on it.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Build and run the tests. Each repository has one solution (`.slnx`) at its root:

   ```bash
   dotnet build --configuration Release
   dotnet test --configuration Release
   ```

   You need the .NET SDK the repository's `global.json` names, if it has one, otherwise the latest .NET SDK. The tests run against every target framework, so install the .NET 10 runtime as well.
3. Open a pull request against `main` and describe what the change does and why.

## Guidelines

- **Tests:** a bug fix comes with a test that fails without it, and a feature comes with tests of its behavior.
- **Code style:** follow the style of the code around your change, and leave no build warnings. Where the repository has an `.editorconfig`, the build enforces it, and `dotnet format` fixes most issues.
- **Documentation:** every public member has XML documentation comments. Update the README when the behavior a user sees changes.
- **Breaking changes:** the major version follows the .NET major version, not SemVer, so a minor release can contain a breaking change. Call it out in the pull request, so it reaches the release notes with migration guidance.
- **Dependencies:** keep them to a minimum, and add none to the `*.Abstractions` packages.

## License

By contributing, you agree that your contributions are licensed under the MIT License of the repository.
