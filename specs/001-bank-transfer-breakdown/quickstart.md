# Quickstart Validation Guide

**Feature**: [Bank Transfer Breakdown](./spec.md)

This guide defines the end-to-end checks to run after implementation. Planning does not build or execute the app.

## Prerequisites

- Windows with the .NET 11 SDK and Windows Desktop runtime installed.
- A writable folder containing the application executable, because settings are stored beside the executable.
- See [the data model](./data-model.md) for persisted data and [the UI contract](./contracts/winforms-ui.md) for expected interactions and typography.

## Build and test

From the repository root after implementation:

```powershell
dotnet test FLArranger.slnx
```

Expected: the WinForms application and MSTest project build, and all calculation, validation, and persistence tests pass.

Launch the app with:

```powershell
dotnet run --project FLArranger/FLArranger.csproj
```

## Manual acceptance scenarios

1. **First launch and settings persistence**: Configure a USD payment amount, choose EUR or VES, and save two uniquely named recipients whose USD allocations are below the payment amount. Verify `settings.json` is created beside the executable; close and relaunch; verify the values remain.
2. **Calculation and display**: With a USD payment of 1,000, EUR selected, recipient allocations of USD 200 and USD 300, and EUR 1,500 received, verify the rate is 1.5000 EUR/USD, transfers are EUR 300.00 and EUR 450.00, and the primary remainder is EUR 750.00. Verify recipient names, transfer amounts, and the remainder are at least 20 points and readable at the current display scaling. Record elapsed time from beginning received-amount entry to complete result; it must be at most 30 seconds.
3. **Full distribution, no recipients, and rounding adjustment**: Verify allocations equal to the payment amount yield zero remainder without a negative result, and zero configured recipients leave the full amount in the primary account. Use a test case that triggers over-allocation reconciliation; verify adjusted transfers follow amount-descending/configured-order precedence, the adjustment is identified, no amount is negative, and the total reconciles exactly.
4. **Invalid inputs**: Attempt to save zero/negative/non-numeric configuration values, values with more than two fractional digits, duplicate recipient names differing only by case/whitespace, and distributions above the payment total; calculate with missing or invalid received input. Verify clear errors and no success-shaped result.
5. **Storage failure and recovery**: Run from a directory without write permission or make the settings file unreadable/malformed. Verify the application reports the failure, does not silently save elsewhere or overwrite the file, and offers retry, exit without changes, or explicitly acknowledged replacement with valid settings.
6. **No bank action**: Complete calculations and confirm no bank account connection or transfer is initiated.
