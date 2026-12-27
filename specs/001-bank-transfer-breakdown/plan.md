# Implementation Plan: Bank Transfer Breakdown

**Branch**: `001-bank-transfer-breakdown` | **Date**: 2026-12-27 | **Spec**: [spec.md](./spec.md)

## Summary

Build on the existing single-project WinForms application targeting .NET 11. Provide reusable settings for the fixed USD payment amount, recipient nicknames and fixed USD allocations, and one selected local currency. Calculate a reconciled local-currency breakdown using the rate rounded to four decimal places, persist settings in a JSON file next to the executable, and display transfer-critical information at a minimum of 20 points.

## Technical Context

**Language/Version**: C#; .NET 11 (`net11.0-windows`), already configured in the existing project.

**Primary Dependencies**: .NET Windows Forms and `System.Text.Json`; no additional runtime packages are currently justified.

**Storage**: Versioned JSON settings file (`settings.json`) in `AppContext.BaseDirectory`; this is the directory containing the application executable, not the process working directory. The deployment directory MUST be writable by the running user. A missing settings file means first launch. Unreadable, malformed, unsupported-version, or invalid settings MUST be reported and MUST NOT be silently replaced. The user can retry, exit without changing the file, or explicitly replace it with newly entered valid settings after acknowledging replacement; failed saves leave the previous file unchanged.

**Testing**: MSTest with `dotnet test`; pure calculation and settings validation tests plus Windows-targeted persistence/UI checks where needed. The repository currently has no test project.

**Target Platform**: Windows desktop with .NET 11 Windows Desktop runtime.

**Project Type**: Existing C# WinForms desktop application.

**Performance Goals**: With valid settings loaded and the calculation screen open, the user can enter a received amount and see the complete breakdown within 30 seconds, measured from the first amount input to display of the complete result. Local calculation and settings operations MUST run without blocking the UI thread; no network service is needed.

**Constraints**: Support EUR and VES, each with two fractional digits. Reject payment, allocation, or received amounts with fractional precision beyond the applicable two-digit limit. Derive the local-currency-per-USD rate from received amount divided by configured USD payment and round it to four decimal places using midpoint-away-from-zero; round each transfer to the currency's smallest unit with the same midpoint rule. Reconcile any excess deterministically to the primary-account remainder without negative amounts. Recipient name, recipient transfer amount, and primary-account remainder MUST each be displayed at a font size of at least 20 points. The app MUST NOT store bank account numbers or initiate transfers.

**Scale/Scope**: Single-user, local desktop application with one reusable settings file and a user-configured list of recipient entries; no concurrent editing, account connectivity, payment history, or external exchange-rate integration.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **Maintainable code quality**: PASS — retain the existing single application project and separate calculation/persistence/UI responsibilities without introducing unnecessary dependencies.
- **Verified behavior**: PASS — plan includes automated checks for calculations, invalid settings, persistence, and reconciliation.
- **Consistent, accessible UX**: PASS — provide keyboard-accessible controls, visible focus, clear validation, and consistent transfer presentation; the minimum 20-point transfer details must fit at common display scaling.
- **Measured performance**: PASS — the 30-second task goal is measurable; calculations are local and must not block the UI thread.
- **Focused WinForms design**: PASS — keep the existing C# WinForms/.NET 11 application and use WinForms controls for the desktop interaction.
- **Data location risk**: CONDITION — the requested executable-adjacent JSON file is writable only when deployment permissions allow it. Deploy to a user-writable directory; if a settings read/write fails, surface the error and do not silently write elsewhere.

**Pre-design gate**: PASS, with the executable-directory write-permission condition carried into deployment validation.

## Project Structure

### Documentation (this feature)

```text
specs/001-bank-transfer-breakdown/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/winforms-ui.md
└── tasks.md             # Generated later by /speckit-tasks
```

### Source Code (repository root)
```text
FLArranger/
├── Program.cs
├── MainForm.cs
├── MainForm.Designer.cs
├── SettingsForm.cs
├── Models/
│   ├── AppSettings.cs
│   ├── RecipientSetting.cs
│   └── PaymentBreakdown.cs
├── Services/
│   ├── AppSettingsValidator.cs
│   ├── BreakdownCalculator.cs
│   ├── SettingsStore.cs
│   └── CurrencyCatalog.cs
└── FLArranger.csproj

FLArranger.Tests/
├── BreakdownCalculatorTests.cs
├── AppSettingsValidationTests.cs
├── SettingsRecoveryTests.cs
└── SettingsStoreTests.cs
```

**Structure Decision**: Preserve the existing `FLArranger` WinForms project, replace the default `Form1` entry form with the named `MainForm`, and add focused model and service types for calculation, configuration, and currency metadata. Use a settings form only if a separate screen is needed for configuration. Add one `FLArranger.Tests` MSTest project to the solution for deterministic calculation, validation, and settings-store coverage. Keep the UI contract in `contracts/winforms-ui.md`.

**Post-design Constitution Check**: PASS — the design keeps non-visual calculations separately testable, identifies accessibility and keyboard behavior in the UI contract, constrains the 20-point transfer details, includes an explicit performance goal, and makes executable-directory persistence failures visible. Deployment must use a writable executable directory to meet the requested storage location.

## Complexity Tracking

No constitution violations. One test project is warranted to verify calculations and persistence independently of the UI.

