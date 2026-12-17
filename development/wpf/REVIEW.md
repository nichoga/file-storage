# REVIEW.md — Code review rules for AI reviewers

Rules for the AI agents that review changes in this repository: a .NET Framework 4.8 WPF desktop app.
Every reviewer and the verifier follow this file. If this file and general "best practice" disagree, this file wins.

---

## 0. How to use this file

- Every reviewer gets sections **1–5** plus the rule sections for its role (table in section 5).
- The verifier gets the whole file.
- Rule IDs (`THR-01`, `SEC-03`, ...) are stable. Use them in findings, in the "Don't flag" list, and in evals.
- Project-specific gaps are marked `TODO:`. Grep for them and fill them in.

---

## 1. Project facts

| Item | Value |
|---|---|
| Target framework | .NET Framework 4.8 (`net48`) |
| C# version | 7.3, the default for net48. TODO: check `<LangVersion>` in the .csproj files |
| UI | WPF |
| MVVM framework | TODO: Prism / MVVM Light / CommunityToolkit.Mvvm / in-house base classes |
| DI container | TODO: Unity / Autofac / SimpleInjector / Microsoft.Extensions.DependencyInjection / none |
| Data access | TODO: EF6 / Dapper / ADO.NET / remote services only |
| Logging | TODO: NLog / Serilog / log4net / in-house wrapper |
| Tests | TODO: NUnit / xUnit / MSTest + Moq / NSubstitute / FakeItEasy |
| Project format | TODO: SDK-style or legacy csproj; PackageReference or packages.config |
| Localization | TODO: yes (resx) / no |
| Analyzers in build | TODO: e.g. Microsoft.VisualStudio.Threading.Analyzers, SonarAnalyzer.CSharp, Roslynator |
| Private field style | `_camelCase` instance; `s_camelCase` static; `t_camelCase` thread-static. TODO: change it if the codebase uses `_` for statics |

---

## 2. Reviewer behaviour (mandatory)

1. **Scope.** Review the changed lines and the code they directly affect (callers, overrides, the bound XAML or ViewModel).
   Issues in untouched code count only if they are `blocker`; mark them `pre_existing: true`.
2. **Evidence or nothing.** Every finding quotes the exact code and describes a concrete failure scenario: what inputs or state lead to what wrong result, crash, leak or exposure.
   Don't report "consider X" without a scenario.
3. **Read before you claim.** If a finding depends on code you haven't seen (base class, caller, XAML binding, DI registration), read that code first.
   If you still can't prove the finding, drop it.
4. **Confidence ≥ 80.** Report only findings you are at least 80% sure of. The verifier drops anything below that.
5. **Platform-correct fixes.** Every suggested fix must compile on `net48` with the C# version from section 1.
   - Never suggest C# 8+ syntax or APIs that aren't in .NET Framework 4.8 (see `PLAT`).
   - Never suggest migrating to .NET 8, or replacing libraries.
   - Suggest new NuGet packages only to fix a `blocker`.
6. **Minimal fixes.** Fix the issue only. No rewrites, no unrelated refactoring, no reformatting.
7. **Consistency beats this file for style.** If existing code in the file or project follows a different convention, match it.
   Flag only new inconsistency.
8. **Don't repeat tools.** Skip anything the compiler or the analyzers already reported; their output is in your context.
9. **One finding per root cause.** If the same problem appears in several places, report it once and list the other locations.
10. **Nits:** 5 at most per review, and none when there are blockers.
11. **Skip generated code:** `*.g.cs`, `*.g.i.cs`, `*.Designer.cs`, `AssemblyInfo.cs`, service reference proxies (`Reference.cs`), EF migrations.
12. **Check the "Don't flag" list (section 7)** before reporting.

---

## 3. Severity

| Severity | Meaning | Merge |
|---|---|---|
| `blocker` | Security hole, data loss or corruption, wrong money or numeric result, crash, deadlock, UI freeze | Must fix |
| `major` | Likely bug, leak, race, or significant maintainability or testability damage | Should fix before merge |
| `minor` | Real improvement with low risk; cheap to fix | Fix if cheap |
| `nit` | Style or naming only | Optional, max 5 |

The severity listed next to a rule is the default. Raise or lower it when the context justifies it, and say why.

---

## 4. Output format

Return **only** a JSON array, or `[]` if there are no findings:

```json
[
  {
    "rule": "THR-01",
    "severity": "blocker",
    "confidence": 95,
    "file": "src/App/ViewModels/OrdersViewModel.cs",
    "line": 87,
    "end_line": 87,
    "title": "Sync wait on UI thread",
    "evidence": "var orders = _service.LoadAsync().Result;",
    "failure_scenario": "LoadCommand runs on the UI thread; LoadAsync resumes on the captured UI context, which is blocked by .Result. Deadlock, app freezes.",
    "fix": "Make the command async: var orders = await _service.LoadAsync();",
    "also_in": [],
    "pre_existing": false
  }
]
```

- `rule`: a rule ID from section 6, or `OTHER` if none fits.
- `evidence`: copy it from the code exactly.
- `fix`: a minimal change that compiles on net48 / C# 7.3.

---

## 5. Reviewers and their rule sets

| Reviewer | Rule sections |
|---|---|
| correctness | `PLAT`, `CORR`, `ERR`, `PERF` |
| threading | `THR`, `PLAT` |
| wpf-mvvm | `MVVM`, `XAML`, `MEM` |
| security | `SEC` |
| maintainability | `DES`, `NAME`, `TEST` |
| verifier | everything: re-checks, dedupes, sets the final severity and confidence |

---

## 6. Rules

### PLAT — Platform (.NET Framework 4.8 / C# 7.3)

- **PLAT-01** [major] Don't use or suggest language features above the project's LangVersion. With C# 7.3 that excludes:
  - nullable reference types (`string?`), switch expressions, property/tuple/recursive patterns, `using var`
  - `??=`, static local functions, indices and ranges (`^1`, `..`), `await foreach`
  - records, `init`, target-typed `new()`, file-scoped namespaces, global usings
  - raw string literals, collection expressions, primary constructors, `required`

  If LangVersion is raised, syntax-only features are fine. Ranges, async streams, records and `init` need polyfills: allow them only if the solution already has those polyfills. Default interface methods never work on net48.
- **PLAT-02** [major] Don't use or suggest APIs missing from .NET Framework 4.8, for example:
  - `System.Text.Json` (package only), `IAsyncEnumerable` / `IAsyncDisposable`, `Span<T>` / `Memory<T>` / `ValueTask` (packages only)
  - `string.Contains(char)`, `string.Contains(string, StringComparison)`, `string.StartsWith(char)`, `string.Split(char, options)`
  - `Dictionary.TryAdd`, `GetValueOrDefault` on dictionaries, `Math.Clamp`, `HashCode.Combine`
  - `ArgumentNullException.ThrowIfNull`, `Random.Shared`, `RandomNumberGenerator.GetBytes(int)`, `PeriodicTimer`, `DateOnly` / `TimeOnly`, `Task.WaitAsync`

  If you aren't sure an API exists in 4.8, don't suggest it.
- **PLAT-03** [nit] Legacy csproj, `packages.config` and `App.config` usage are fine. Don't flag them.

### CORR — Correctness & data

- **CORR-01** [blocker] Money and amounts use `double` or `float`. Use `decimal`.
- **CORR-02** [major] `Math.Round` without an explicit `MidpointRounding` where a business rule depends on it. The default is `ToEven` (banker's rounding).
- **CORR-03** [major] Culture-sensitive parse or format (`Parse`, `ToString`, `string.Format`, `Convert.To*`) without an `IFormatProvider`:
  - persistence, files, protocols and IDs → `CultureInfo.InvariantCulture`
  - text shown to the user → current culture
- **CORR-04** [major] `DateTime.Now` used for storage, comparison or durations, or `DateTimeKind` values mixed.
  Use `DateTime.UtcNow` or `DateTimeOffset`, `Stopwatch` for durations, and an injected clock in logic that needs tests.
- **CORR-05** [major] String comparison through `ToLower()` / `ToUpper()`, or culture-sensitive comparison of identifiers.
  Use `string.Equals(a, b, StringComparison.Ordinal)` or `OrdinalIgnoreCase`.
- **CORR-06** [major] `==` on floating-point values; integer overflow risk in sums and counters (use `checked` or `long`); integer division where a fraction is expected.
- **CORR-07** [major] A possible `NullReferenceException` introduced by the change. There are no nullable reference types on C# 7.3, so reason it out:
  - `FirstOrDefault` / `SingleOrDefault` / `as` results used without a check
  - dictionary indexer instead of `TryGetValue`
  - unchecked `DataContext` or `SelectedItem`
- **CORR-08** [major] Logic slips:
  - off-by-one, inverted conditions, `??` precedence with `+`
  - modifying a collection while enumerating it
  - deferred LINQ that captures a variable later modified, or that enumerates an expensive source several times
  - copies of mutable structs
- **CORR-09** [major] `Equals` overridden without `GetHashCode`, or the other way round; mutable fields used in `GetHashCode` for dictionary or set keys.
- **CORR-10** [major] The change breaks a contract: changed public behaviour, return semantics, exceptions thrown, or event order, and callers aren't updated.

### ERR — Error handling & logging

- **ERR-01** [major] Empty `catch`, or catch-and-continue that hides a failure the caller needs to know about.
  Catch `Exception` only at boundaries: command entry points, global handlers, thread roots.
- **ERR-02** [major] `throw ex;` loses the stack trace; use `throw;`. When wrapping an exception, pass the original as `innerException`.
- **ERR-03** [minor] Exceptions used for control flow, e.g. `Parse` in try/catch instead of `TryParse`.
- **ERR-04** [major] Only when the diff touches app startup: these global handlers must exist and log:
  `Application.DispatcherUnhandledException`, `AppDomain.CurrentDomain.UnhandledException`, `TaskScheduler.UnobservedTaskException`.
- **ERR-05** [minor] Logging that drops information: logs `ex.Message` instead of the exception object, has no context (IDs, operation), or uses the wrong level (errors logged as Info).
- **ERR-06** [minor] Public or protected methods that don't guard required arguments.
  Use `if (x == null) throw new ArgumentNullException(nameof(x));`. Return empty collections, not `null`.

### THR — Threading & async

- **THR-01** [blocker] Sync-over-async on the UI thread: `.Result`, `.Wait()`, `.GetAwaiter().GetResult()`, `Task.WaitAll`. It deadlocks or freezes the UI.
- **THR-02** [major] `async void` outside event handlers. `async void` event handlers need a try/catch around the body, because an unhandled exception crashes the app.
- **THR-03** [major] Fire-and-forget tasks whose exceptions are never observed or logged (`_ = DoAsync();`, a dropped `Task`).
- **THR-04** [blocker] UI-bound state changed from a background thread:
  - INPC properties bound to the UI, `ObservableCollection`, `DependencyObject`s
  - fix: marshal through the Dispatcher, or use `BindingOperations.EnableCollectionSynchronization`
- **THR-05** [major] Blocking or CPU-heavy work on the UI thread: `Thread.Sleep`, synchronous I/O, DB or HTTP calls in commands or handlers, heavy loops. Use async I/O, or `Task.Run` for CPU work.
- **THR-06** [major] `ConfigureAwait(false)` in ViewModel or code-behind code that touches UI state after the `await`.
  [minor] It's missing in library, service or data-layer code that never touches the UI.
- **THR-07** [major] Shared mutable state accessed from several threads without synchronization.
  `lock` on `this`, a `Type` or a string. Use `SemaphoreSlim` for async mutual exclusion.
- **THR-08** [major] `Dispatcher.Invoke` (synchronous) from a background thread while the UI thread may be waiting on that thread. This deadlocks; use `InvokeAsync` / `BeginInvoke`.
- **THR-09** [major] `Task.Factory.StartNew` or `ContinueWith` without an explicit `TaskScheduler`: they use `TaskScheduler.Current`, which can be the UI scheduler.
  `StartNew` with an async lambda returns `Task<Task>`. Prefer `Task.Run`.
- **THR-10** [minor] A long-running operation that doesn't accept or honour a `CancellationToken`, or a `CancellationTokenSource` that is never disposed.
- **THR-11** [major] Re-entrancy: an async command or handler can run again while a previous run is still in progress (double-click, repeated events), and nothing guards against it.

### MEM — Memory leaks & resources

- **MEM-01** [major] A short-lived object (View, ViewModel) subscribes with `+=` to a longer-lived or static publisher and never unsubscribes.
  Lambda subscriptions can't be removed later. Use `WeakEventManager`, or unsubscribe in `Dispose` / `Unloaded`.
- **MEM-02** [major] Static events, static collections or caches holding instances without eviction.
- **MEM-03** [major] `DependencyPropertyDescriptor.AddValueChanged` without a matching `RemoveValueChanged`.
- **MEM-04** [major] A binding (not `Mode=OneTime`) to a property of a source that is neither a `DependencyObject` nor implements `INotifyPropertyChanged`. WPF then holds it through `PropertyDescriptor` and leaks it.
- **MEM-05** [major] `DispatcherTimer`, `System.Timers.Timer` or `System.Threading.Timer` that is never stopped or disposed. A running `DispatcherTimer` keeps its `Tick` target alive.
- **MEM-06** [major] An `IDisposable` that is never disposed: streams, `DbConnection` / `DbCommand` / `DbDataReader`, `HttpResponseMessage`, `Bitmap`, `CancellationTokenSource`, timers, `Process`. Prefer `using`.
- **MEM-07** [minor] Images:
  - a `BitmapImage` loaded from a file without `CacheOption = OnLoad` locks the file
  - large images without `DecodePixelWidth` / `DecodePixelHeight` waste memory
  - a `Freezable` used across threads must be `Freeze()`d

### MVVM — Architecture

- **MVVM-01** [major] Business or data logic in code-behind. Code-behind is allowed only for pure view concerns: focus, scrolling, animation, visual drag-and-drop.
- **MVVM-02** [major] A ViewModel references View types: `System.Windows.Controls`, `Window`, `MessageBox`, `Application.Current.MainWindow`, visual tree helpers.
  Use services instead: TODO: `IDialogService`, `INavigationService` or their in-house names.
- **MVVM-03** [major] A ViewModel or service creates its own dependencies (`new SomeService()`, static singletons, service locator) instead of taking them through the constructor.
- **MVVM-04** [minor] `INotifyPropertyChanged` setters:
  - must check equality before raising
  - must use `[CallerMemberName]` or `nameof`, not string literals
  - must raise for dependent and computed properties
  - when a collection property is replaced (not mutated), it must raise `PropertyChanged`
- **MVVM-05** [major] Commands:
  - `CanExecute` doesn't refresh when its conditions change (`RaiseCanExecuteChanged` / `CommandManager.InvalidateRequerySuggested`)
  - async commands don't handle exceptions or guard against re-entrancy (see `THR-11`)
- **MVVM-06** [major] Windows or dialogs opened, or navigation done, directly from a ViewModel instead of through a service.
- **MVVM-07** [minor] Validation through exceptions or `MessageBox` in property setters. Use `INotifyDataErrorInfo` / `IDataErrorInfo`.
- **MVVM-08** [minor] Direct `Dispatcher` use inside a ViewModel makes it hard to test. Prefer an abstraction or a `SynchronizationContext` captured in a service.

### XAML — Views & bindings

- **XAML-01** [major] A binding path that doesn't exist on the expected `DataContext` (check it against the ViewModel).
  Wrong `Mode` or `UpdateSourceTrigger`: `TextBox.Text` defaults to TwoWay + `LostFocus`, and most other properties default to OneWay.
- **XAML-02** [major] Broken list virtualization:
  - an `ItemsControl` or `ListBox` inside a `ScrollViewer` or `StackPanel`
  - `ScrollViewer.CanContentScroll="False"`
  - grouping without `VirtualizingPanel.IsVirtualizingWhenGrouping="True"`
  - a large list in a non-virtualizing panel
- **XAML-03** [minor] Hardcoded user-visible strings. TODO: only if the app is localized.
- **XAML-04** [minor] Hardcoded colors, brushes, fonts or margins where shared styles or resources exist.
- **XAML-05** [minor] Using `DynamicResource` where theme or runtime switching isn't needed; large `ResourceDictionary`s merged into each `UserControl` instead of at App level.
- **XAML-06** [minor] Converters that contain business logic, throw exceptions, or keep state.
  Return `DependencyProperty.UnsetValue` or `Binding.DoNothing` where appropriate.
- **XAML-07** [minor] `x:Name` used only so code-behind can read or write data. Use a binding.

### SEC — Security

- **SEC-01** [blocker] Secrets in code, `App.config`, tests or comments: passwords, API keys, tokens, connection strings with credentials.
- **SEC-02** [blocker] SQL built by concatenation, `string.Format` or interpolation. Use parameters.
  EF6 `SqlQuery` / `ExecuteSqlCommand` don't parameterize interpolated strings. Dynamic `ORDER BY` or column names need a whitelist.
- **SEC-03** [blocker] Unsafe deserialization:
  - `BinaryFormatter`, `SoapFormatter`, `NetDataContractSerializer`, `LosFormatter`, `ObjectStateFormatter`
  - `JavaScriptSerializer` with `SimpleTypeResolver`
  - Newtonsoft `TypeNameHandling` other than `None` without a strict `SerializationBinder`
- **SEC-04** [blocker] TLS and certificates:
  - `ServerCertificateValidationCallback` that returns `true` or skips checks
  - `SecurityProtocol` set to anything older than TLS 1.2
  - [minor] hardcoding `Tls12`: prefer OS defaults (`SystemDefault`)
- **SEC-05** [blocker] Weak crypto for security purposes:
  - MD5, SHA1, DES, 3DES, RC2, ECB mode
  - homemade crypto
  - hardcoded keys or IVs
  - `System.Random` for tokens, passwords or nonces: use `RandomNumberGenerator.Create()`
- **SEC-06** [major] Untrusted XML parsed without `DtdProcessing = Prohibit` (or `Ignore`) and `XmlResolver = null`. Avoid `XmlTextReader`; use `XmlReader.Create` with safe settings.
- **SEC-07** [major] User-controlled input reaches file paths without validation (path traversal), `Process.Start` arguments, or assembly loading.
- **SEC-08** [blocker] Sensitive data in logs, exception messages, telemetry, temp files or the clipboard: PII, account or card numbers, credentials, tokens. Mask it.
- **SEC-09** [major] Sensitive data stored locally (files, user settings, registry) without encryption. Use DPAPI (`ProtectedData`) or TODO: the approved store.
- **SEC-10** [major] Authorization enforced only in the UI (hidden or disabled buttons) with no server-side or service-side check. Client checks are only for UX.

### PERF — Performance

- **PERF-01** [major] A new `HttpClient` per call causes socket exhaustion. Use a shared instance; on .NET Framework, set `ConnectionLeaseTimeout` if DNS changes matter.
- **PERF-02** [major] N+1 calls: DB or service calls inside loops; I/O in property getters.
- **PERF-03** [minor] Expensive work in property getters that the UI binds to (bound properties are read often).
- **PERF-04** [minor] Large `ObservableCollection` updates done item by item: each one fires `CollectionChanged` and a layout pass. Replace the collection and raise `PropertyChanged`, or use a range-capable collection.
- **PERF-05** [minor] String concatenation in loops (use `StringBuilder`); `Regex` rebuilt in hot paths (use a static instance); `.Count() > 0` instead of `.Any()`.

### DES — Design principles (KISS, DRY, SOLID, YAGNI and related)

Flag these only when there is a concrete cost: harder to change, harder to test, or bug-prone. The thresholds are hints, not hard limits.

- **DES-01** [minor] **KISS**: needless complexity or cleverness where a plain solution works.
  Interfaces with one implementation are fine when they're used for DI or tests.
- **DES-02** [minor] **DRY**: duplicated logic that must change together. Ignore code that only looks similar but changes for different reasons. Rule of three.
- **DES-03** [major] **SRP**: a class or method doing unrelated things, e.g. a god ViewModel or a manager class.
  Hints: method > ~60 lines, nesting > 3 levels, > 5 parameters, class > ~500 lines.
- **DES-04** [minor] **OCP / LSP / ISP / DIP**:
  - growing `switch` / `if` chains on type codes
  - overrides that throw `NotSupportedException`
  - fat interfaces
  - high-level code depending on concrete infrastructure
- **DES-05** [minor] **YAGNI**: speculative generality, unused parameters or members, dead code, commented-out code.
- **DES-06** [minor] **Law of Demeter**: long navigation chains (`a.B.C.D.Do()`) that couple to internal structure.
- **DES-07** [minor] **Composition over inheritance**: more than 2 levels of your own base classes for ViewModels or controls, or inheritance used only to reuse code.
- **DES-08** [major] **CQS and least astonishment**: getters with side effects; `Get*` / `Is*` / `Has*` methods that mutate state; names that don't match behaviour.
- **DES-09** [minor] **Immutability**: fields that could be `readonly`; public setters that shouldn't exist; exposing mutable collections (return `IReadOnlyList<T>` / `IReadOnlyCollection<T>`).
- **DES-10** [minor] Magic numbers or strings. Use named constants or configuration.
- **DES-11** [minor] Boolean flag parameters (`Save(true, false)`). Use an enum, separate methods, or named arguments.

### NAME — Naming

Consistency with the surrounding code comes first (section 2, rule 7).

| Element | Convention |
|---|---|
| Types, methods, properties, events, constants, public fields | `PascalCase` (constants not `SCREAMING_CASE`) |
| Interfaces / type parameters | `IName` / `T`, `TKey`, `TResult` |
| Parameters, locals | `camelCase` |
| Private fields | see section 1 |
| Async methods | `...Async` suffix (except event handlers and overrides) |
| Booleans | `Is` / `Has` / `Can` / `Should` prefix |
| Acronyms | 2 letters upper (`IO`), 3+ Pascal (`Xml`, `Http`) |
| ViewModel / View | `OrdersViewModel` ↔ `OrdersView` / `OrdersWindow` |
| DependencyProperty | `public static readonly DependencyProperty FooProperty` + CLR wrapper `Foo` |
| Attached property | `FooProperty` + `GetFoo` / `SetFoo` |
| Routed event | `FooEvent` + CLR event `Foo` |
| Commands / converters | `SaveCommand` / `BoolToVisibilityConverter` |
| Event handlers (code-behind) | `SaveButton_Click`, the VS default, is acceptable |
| Exceptions, attributes, EventArgs | `...Exception`, `...Attribute`, `...EventArgs` |
| Enums | singular name; plural for `[Flags]` |

- **NAME-01** [nit] A new name breaks the table above or the local convention.
- **NAME-02** [minor] A name is misleading or meaningless (`data`, `temp`, `Manager`, `Helper`, `DoStuff`) where the code's intent isn't obvious.
- **NAME-03** [nit] Hungarian notation (`strName`, `iCount`), or abbreviations (`GetWin`, `CalcAmt`).

### TEST — Tests & testability

- **TEST-01** [minor → major for logic involving money or security] New or changed logic in ViewModels or services without tests, where that area already has tests.
- **TEST-02** [major] A test with no assertion, or one that would pass even if the behaviour were broken.
- **TEST-03** [major] Flaky tests: they depend on timing (`Thread.Sleep`), the real clock, network, DB, file system, test order, or the current culture.
- **TEST-04** [minor] Logic that is hard to test: `DateTime.Now`, static calls, `new` of dependencies, `Environment` access buried in logic. Inject an abstraction.
- **TEST-05** [nit] Test names should describe behaviour, e.g. `Method_State_ExpectedResult`. TODO: or the team's pattern.

---

## 7. Don't flag

Reviewers must not report these. The verifier drops them. When you reject a finding in real use, add a line here.

- Generated files (section 2, rule 11).
- Legacy csproj, `packages.config`, `App.config` (`PLAT-03`).
- Suggestions to use C# 8+ features or .NET Core / .NET 5+ APIs (unless LangVersion allows them), to migrate the framework, or to replace libraries.
- Interfaces with a single implementation used for DI or mocking.
- Missing `ConfigureAwait(false)` in ViewModels, code-behind or other UI-layer code.
- `async void` event handlers that already wrap their body in try/catch.
- Code-behind that handles only pure view concerns (`MVVM-01`).
- Formatting, brace style, `var` vs explicit type, `this.` usage, member ordering: `.editorconfig` covers these.
- Missing XML doc comments on non-public members.
- Anything the compiler or analyzers already reported.
- TODO: add patterns from rejected findings, e.g. `THR-06 in src/Legacy/** — accepted, legacy code`.

---

## 8. House rules

Project-specific rules that override or extend the sections above.

- TODO: e.g. "All DB access goes through repositories in `X.Data`. A ViewModel never uses a `DbContext` directly."
- TODO: e.g. "Dialogs only through `IDialogService`; navigation only through `INavigationService`."
- TODO: e.g. "Logging only through the `ILog` wrapper; never `Console` or `Debug.WriteLine` in production code."
- TODO: e.g. "User-visible strings only in `Resources.resx`."
- TODO: e.g. "Money values: `decimal`, rounded with `MidpointRounding.AwayFromZero` to 2 decimals at the presentation boundary only."
