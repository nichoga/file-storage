# file-storage

Personal collection of sheet music, reference documents and reusable development settings.

## Directory guide

- The repository root contains piano scores, a roadmap and a WPF project handoff.
- [development/wpf/](development/wpf/) contains coding standards for WPF applications using MVVM on .NET Framework 4.8. The default language version is C# 7.3 unless the project specifies another version.

## Using the WPF standards

Copy both files into the target solution directory. If the solution already has either file, merge the relevant rules. The `root = true` setting stops EditorConfig from looking for settings in parent directories.

- [.editorconfig](development/wpf/.editorconfig) configures indentation, line endings, C# formatting and naming diagnostics in Visual Studio 2022.
- [AGENTS.md](development/wpf/AGENTS.md) guides OpenCode with Qwen on MVVM boundaries, XAML conventions and validation. Review XAML attribute order and resource naming manually.
