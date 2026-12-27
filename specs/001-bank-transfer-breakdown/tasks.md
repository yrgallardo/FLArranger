# Tasks: Bank Transfer Breakdown

**Input**: [Design documents](./)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/winforms-ui.md, quickstart.md

**Tests**: Included because the project constitution requires automated tests for observable behavior and relevant failure/boundary cases.

**Organization**: Tasks are grouped by user story to support incremental delivery and independent validation.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel with other marked tasks because files differ and prerequisites are met.
- **[Story]**: User story label for story-phase tasks.
- Each task names the exact file path to create or update.

## Phase 1: Setup

**Purpose**: Add the automated test project to the existing .NET 11 Windows Forms solution.

- [ ] T001 Create the `FLArranger.Tests` MSTest project targeting `net11.0-windows` and reference `FLArranger/FLArranger.csproj` in `FLArranger.Tests/FLArranger.Tests.csproj`.
- [ ] T002 Add `FLArranger.Tests/FLArranger.Tests.csproj` to `FLArranger.slnx`.

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Define shared settings models and a local currency catalog before either story's settings or calculations are implemented.

- [ ] T003 [P] Create the persisted settings model in `FLArranger/Models/AppSettings.cs`, implementing the canonical `AppSettings.schemaVersion`, `AppSettings.usdPaymentAmount`, `AppSettings.localCurrencyCode`, and `AppSettings.recipients` definitions and validation in `data-model.md`.
- [ ] T004 [P] Create the recipient settings model in `FLArranger/Models/RecipientSetting.cs`, implementing the canonical `RecipientSetting.id`, `RecipientSetting.name`, and `RecipientSetting.usdDistributionAmount` definitions and validation in `data-model.md`.
- [ ] T005 [P] Create the supported standard-currency catalog in `FLArranger/Services/CurrencyCatalog.cs`, implementing the canonical `LocalCurrency.code`, `LocalCurrency.displayName`, and `LocalCurrency.minorUnitDigits` definitions in `data-model.md` without a network dependency.

**Checkpoint**: Shared settings, recipient, and currency types are available to both story phases.

## Phase 3: User Story 1 - Configure Payment and Accounts (Priority: P1) - MVP

**Goal**: Save the payment amount, one local currency, and named recipient USD allocations as reusable settings without storing bank account numbers.

**Independent Test**: Configure valid settings in a writable application directory, restart the application, and verify all settings persist. Verify invalid or unreadable settings produce clear errors without overwriting the settings file or reporting success.

### Tests for User Story 1

- [ ] T006 [P] [US1] Add settings validation tests for positive payment and recipient amounts, rejection of more than two fractional digits, supported EUR/VES codes, duplicate names after trim/case normalization, empty recipient lists, and distributions exceeding the payment total in `FLArranger.Tests/AppSettingsValidationTests.cs`; cite `data-model.md` fields `AppSettings.usdPaymentAmount`, `AppSettings.localCurrencyCode`, `AppSettings.recipients`, and `RecipientSetting.usdDistributionAmount`.
- [ ] T007 [P] [US1] Add settings-store tests for first-run absence, JSON round-trip persistence, malformed/unreadable-file retry/exit/explicit-replacement behavior, failed saves, and preservation of existing data in `FLArranger.Tests/SettingsStoreTests.cs`; cite `data-model.md` fields `AppSettings.schemaVersion`, `AppSettings.usdPaymentAmount`, `AppSettings.localCurrencyCode`, `AppSettings.recipients`, `RecipientSetting.id`, `RecipientSetting.name`, and `RecipientSetting.usdDistributionAmount`.

### Implementation for User Story 1

- [ ] T008 [US1] Implement versioned JSON load/save and safe replacement in `FLArranger/Services/SettingsStore.cs`, using `AppContext.BaseDirectory` for `settings.json`; report I/O and parse failures without silent defaults, overwrite-on-error, alternate-location fallback, or success-shaped results, and support retry, exit, or explicitly acknowledged replacement after malformed/unreadable settings.
- [ ] T009 [US1] Create the settings form in `FLArranger/SettingsForm.cs` to edit the USD payment amount, choose EUR or VES, and add/edit/remove/order named recipients; reject precision beyond two digits and duplicate names after trimming/case normalization, and display actionable errors without requesting or persisting bank account numbers.
- [ ] T010 [US1] Replace the default form startup flow with the planned main form in `FLArranger/MainForm.cs`; remove the obsolete `FLArranger/Form1.cs`, `FLArranger/Form1.Designer.cs`, and `FLArranger/Form1.resx` after their responsibilities are migrated; load existing settings, direct first-run users to configure them, and surface load/save errors.

**Checkpoint**: The user can configure and persist settings in the executable directory and recover from invalid settings without silent data loss.

## Phase 4: User Story 2 - Calculate a Payment Breakdown (Priority: P1)

**Goal**: Calculate a per-recipient local-currency breakdown using the configured USD allocations and leave the exact remainder in the primary account.

**Independent Test**: Given settings for USD 1,000 per payment, EUR as local currency, USD 200 and USD 300 recipient allocations, and EUR 1,500 received, derive EUR 1.5000/USD, display transfers of EUR 300.00 and EUR 450.00, and leave EUR 750.00. Confirm all amounts reconcile and no bank transfer is initiated.

### Tests for User Story 2

- [ ] T011 [P] [US2] Add calculator tests for rate and midpoint rounding, rejection of received amounts with excess currency precision, exact allocation, no recipients, invalid inputs, and deterministic over-allocation reconciliation (including tie order and adjusted rows) in `FLArranger.Tests/BreakdownCalculatorTests.cs`; cite `data-model.md` fields `PaymentBreakdownInput.receivedLocalAmount`, `PaymentBreakdown.receivedLocalAmount`, `PaymentBreakdown.localCurrencyCode`, `PaymentBreakdown.localPerUsdRate`, `PaymentBreakdown.recipientTransfers`, and `PaymentBreakdown.primaryRemainder`.

### Implementation for User Story 2

- [ ] T012 [US2] Create the calculation result model and pure breakdown calculator in `FLArranger/Models/PaymentBreakdown.cs` and `FLArranger/Services/BreakdownCalculator.cs`, implementing the canonical `PaymentBreakdownInput.receivedLocalAmount`, `PaymentBreakdown.receivedLocalAmount`, `PaymentBreakdown.localCurrencyCode`, `PaymentBreakdown.localPerUsdRate`, `PaymentBreakdown.recipientTransfers`, and `PaymentBreakdown.primaryRemainder` definitions and precision/reconciliation rules in `data-model.md`.
- [ ] T013 [US2] Extend `FLArranger/MainForm.cs` with received-amount input and a calculate action that consumes saved settings and presents one result view with received amount, inferred rate, recipient transfers, any rounding-adjustment indicator, and primary-account remainder.
- [ ] T014 [US2] Set recipient names, recipient transfer amounts, and the primary-account remainder to at least 20 points in `FLArranger/MainForm.cs`; ensure the result layout remains readable at Windows display scaling by resizing or scrolling rather than reducing required text size.
- [ ] T015 [US2] Add accessible names, keyboard operation, visible focus, and clear validation feedback for all new calculation controls in `FLArranger/MainForm.cs`; do not add bank connectivity or transfer execution.

**Checkpoint**: The user can calculate a valid breakdown, identify each transfer using readable text, and reconcile the result to the amount received.

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Validate integrated scenarios, display requirements, and deployment constraints across both stories.

- [ ] T016 Run `dotnet test FLArranger.slnx` and follow the manual acceptance scenarios in `specs/001-bank-transfer-breakdown/quickstart.md`; verify the 30-second timing criterion and confirm the deployed executable directory is writable.

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 before T002; required test project and solution wiring.
- **Foundational (Phase 2)**: Starts after setup; T003–T005 are parallelizable and block dependent story tasks.
- **User Stories (Phases 3–4)**: Start after foundational models and catalog. US1 supplies persisted settings used by the integrated US2 user flow; calculator tests in US2 can use independent in-memory settings fixtures.
- **Polish (Phase 5)**: Depends on both user stories being integrated.

### User Story Dependencies

- **US1 (P1)**: Depends on setup and foundation; independently delivers reusable settings.
- **US2 (P1)**: Calculator logic and tests are independently testable with fixture settings after foundation; full UI journey depends on US1 settings being available.

### Within Each Story

- Write tests before their corresponding behavior implementation and verify they fail for the missing behavior before completing implementation; shared model/catalog types are prerequisites for their consumer tests.
- Complete shared model and currency-catalog tasks before story-specific tests and code.
- Settings storage precedes settings-form integration; calculation model/service precedes calculation-form integration.
- Keep tasks that modify `FLArranger/MainForm.cs` sequential to avoid same-file conflicts.

### Parallel Opportunities

- T003, T004, and T005 can run in parallel because they create separate files.
- T006, T007, and T011 can be authored in parallel because their test files are separate.
- T011 can be authored independently of US1 UI tasks, using fixture settings.

## Parallel Example: User Story 1

```text
Task: T006 AppSettings validation tests in FLArranger.Tests/AppSettingsValidationTests.cs
Task: T007 SettingsStore tests in FLArranger.Tests/SettingsStoreTests.cs
```

## Implementation Strategy

### MVP First (User Story 1)

1. Complete Phase 1 setup and Phase 2 shared models/catalog.
2. Complete US1 tests and settings/persistence UI.
3. Validate configuration save, restart persistence, invalid input, and storage-error behavior independently.
4. Deliver the configuration increment before proceeding to calculation UI.

### Incremental Delivery

1. Complete Setup and Foundational phases.
2. Deliver US1 reusable configuration and validate it independently.
3. Deliver US2 calculation and transfer breakdown using saved settings.
4. Complete cross-story display, accessibility, and deployment validation.

## Notes

- Tests are required by the project constitution; automated test tasks are included.
- `[P]` indicates tasks that can run independently on separate files after prerequisites are satisfied.
- Every story-phase task is labeled `[US1]` or `[US2]`; setup, foundation, and polish tasks are not story-labeled.
- The executable-adjacent JSON requirement assumes a writable deployment directory; permission failures must remain visible to the user.
- Feature implementation remains gated on the user's explicit `speckit.implement` command.