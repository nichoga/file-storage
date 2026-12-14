# Project Coding Standards

## Technology stack
- .NET Framework 4.8, WPF, MVVM, Visual Studio 2022.
- C# 7.3 unless the project explicitly specifies another version.
- Do not introduce incompatible APIs or language features.

## General rules
- Read .editorconfig and CODING_STANDARDS.md when present.
- Inspect neighboring files and preserve existing architecture and dependencies.
- Do not install NuGet packages without approval.
- Do not modify unrelated files or perform unrelated formatting or refactoring.
- Prefer readable, maintainable code over clever solutions.

## C# naming
- PascalCase for types, methods, properties and constants.
- camelCase for parameters and local variables.
- _camelCase for private instance fields; s_camelCase for private static fields (except constants).
- Prefix interfaces with I.
- Suffix task-based asynchronous methods with Async; exempt required event handlers and inherited contracts.
- Use Is, Has or Can for boolean properties where appropriate.
- Use descriptive names without unnecessary abbreviations.

## C# formatting
- Four spaces, no tabs; Allman braces; always use braces for control statements.
- Prefer lines no longer than 120 characters.
- Use var when the type is obvious, except built-in types.
- Specify accessibility modifiers where applicable.
- Avoid unnecessary regions and comments; use block-scoped namespaces.

## WPF and MVVM
- Keep business logic out of Views and code-behind.
- Use existing ViewModelBase and ICommand implementations.
- Use data binding for UI state and ObservableCollection for mutable bound collections.
- Avoid blocking the UI thread and async void except required event handlers.
- Do not introduce new MVVM frameworks without approval.

## XAML
- Four-space indentation; PascalCase for x:Name and resource keys.
- Name controls only when necessary; avoid Hungarian notation.
- Prefer commands for business actions; use reusable styles and resource dictionaries.
- Avoid hardcoded colors, duplicated styles and unnecessary layout nesting.
- Attribute order: identity, position, dimensions, spacing, content, behavior, appearance.

## Validation
1. Review the diff for unrelated changes.
2. Check naming, formatting and .NET Framework 4.8 compatibility.
3. Run approved formatters and analyzers on changed files when available.
4. Build affected projects and run relevant tests when possible.
5. Report failures, missing tools and unresolved issues.
6. Never claim successful validation without running it.
