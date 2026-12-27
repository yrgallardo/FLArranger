# Research: Bank Transfer Breakdown

**Feature**: [Bank Transfer Breakdown](./spec.md)

## Decisions

### C# WinForms on .NET 11

- **Decision**: Retain the existing SDK-style Windows Forms project, targeting `net11.0-windows` with `UseWindowsForms=true`.
- **Rationale**: These settings already exist in `FLArranger/FLArranger.csproj`, and the installed environment includes .NET SDK 11.0.101 and the Windows Desktop 11.0.1 runtime. Microsoft documents this Windows-specific target framework and the desktop SDK properties for WinForms.
- **Alternatives considered**: A cross-platform UI framework or a non-Windows target would conflict with the requested Windows Forms application.
- **References**: [Desktop SDK project settings](https://learn.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props-desktop#enable-net-desktop-sdk); [OS-specific target frameworks](https://learn.microsoft.com/en-us/dotnet/standard/frameworks#os-specific-tfms); [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core). .NET 11 is an STS release; keep it on the latest servicing patch and review its published support end date before release.

### JSON persistence beside the executable

- **Decision**: Use a JSON file named `settings.json` in `AppContext.BaseDirectory`; serialize the settings with the built-in `System.Text.Json` APIs. Use a versioned settings document and safe replacement when saving.
- **Rationale**: `AppContext.BaseDirectory` resolves the application base directory, unlike the process working directory, which varies with launch context. The application already needs only a small local settings document; an external database or JSON package is not justified.
- **Alternatives considered**: A per-user application-data folder would be the normal choice for mutable settings, but it does not satisfy the explicit executable-adjacent file requirement. The application MUST NOT silently redirect the settings file.
- **Operational constraint**: Standard users may not be able to write in protected install directories such as `Program Files`. Package or deploy the application in a user-writable directory. If the executable directory is not readable or writable as required, display an actionable error and preserve the existing settings; never report a save as successful when it failed.
- **References**: [`AppContext.BaseDirectory`](https://learn.microsoft.com/en-us/dotnet/api/system.appcontext.basedirectory?view=net-11.0); [JSON configuration provider file paths and content copying](https://learn.microsoft.com/en-us/dotnet/core/extensions/configuration-providers#json-configuration-provider); [Windows file security and access rights](https://learn.microsoft.com/en-us/windows/win32/fileio/file-security-and-access-rights); [User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/).

### Automated testing

- **Decision**: Add an MSTest project and run it with `dotnet test`; keep calculation and validation logic testable without creating forms. Add Windows-targeted tests for JSON file I/O as needed.
- **Rationale**: The repository has no existing test project. MSTest is an officially supported .NET test framework and integrates with the existing Visual Studio environment. Keeping monetary logic independent of controls makes deterministic unit tests straightforward.
- **Alternatives considered**: NUnit, xUnit, and TUnit are supported alternatives; adding multiple frameworks is unnecessary. Manual UI verification alone would not provide repeatable calculation and persistence regression checks.
- **References**: [.NET testing overview](https://learn.microsoft.com/en-us/dotnet/core/testing/); [Test platform options](https://learn.microsoft.com/en-us/dotnet/core/testing/test-platforms-overview).

### Transfer information typography

- **Decision**: Treat the specified 20-point minimum as applying to recipient names and amounts and the primary-account remainder shown in the breakdown. Use a layout that remains readable at Windows display scaling and does not clip or hide those values.
- **Rationale**: These are the values users act on when performing manual transfers, so the user's minimum-size requirement is a correctness and usability constraint, not decoration.
- **Alternatives considered**: Applying the minimum to every label and control would unnecessarily constrain the settings experience; smaller type for actionable transfer details would violate the explicit request.

### Currency precision and reconciliation

- **Decision**: Support EUR and VES, both with two minor-unit digits. Reject USD payment/allocation values with more than two fractional digits and received local amounts with more fractional digits than the selected currency supports. Calculate the exchange rate as local received amount divided by configured USD payment and round it to four decimal places before applying it to each USD allocation. Use decimal arithmetic and round midpoint values away from zero. Round each local-currency transfer to its minor unit and calculate the primary remainder from the received amount after final suggested transfers.
- **Rationale**: This implements the clarified rate precision and makes accepted input precision explicit while preserving exact reconciliation in the selected currency.
- **Design guard**: If independent rounding makes recipient transfers exceed the received amount, sort transfer values descending, breaking ties by configured account order. Reduce each in that order by the lesser of its current value or the remaining excess, in minor units, until the excess is eliminated. Identify adjusted transfers in the result; tests must cover over-allocation, ties, and exact reconciliation. This guard prevents an invalid result but does not authorize the application to execute any transfer.

## Environment evidence

The existing solution contains one project, `FLArranger/FLArranger.csproj`, configured for `net11.0-windows` and Windows Forms. No implementation, tests, or build were run as part of planning.
