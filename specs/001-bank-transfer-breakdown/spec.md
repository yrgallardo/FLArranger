# Feature Specification: Bank Transfer Breakdown

**Feature Branch**: `001-bank-transfer-breakdown`

**Created**: 2026-12-27

**Status**: Draft

**Input**: User description: "Build a desktop application that converts an amount received in local currency in the primary bank account into a per-bank-account transfer breakdown. Each bank account has a distribution setting expressed as a fixed USD amount so the app must allow the configuration of those accounts to avoid doing it every single time. The remaining will stay in the primary account. The USD amount received per payment is fixed until the salary changes, so the app must allow the configuration of this value, and to obtain the exchange rate to use in the conversion process, must divide the amount received with the pre-configured value and allocate local-currency transfers to each account according to its USD setting."

## Clarifications

### Session 2026-12-27

- Q: Should recipient transfer amounts always be rounded to two decimal places, or to the smallest unit of the local currency? → A: Round transfers to the local currency's smallest unit.
- Q: Should the exchange rate rounded to four decimal places also be used to calculate transfers, or should it only be displayed that way while transfers use the unrounded rate? → A: Use the exchange rate rounded to four decimal places to calculate recipient transfers.
- Q: Should the local currency be a saved setting used for every breakdown, or should you select it each time? → A: Configure one local currency and use it for every breakdown.
- Q: What information should each recipient account store so you can identify it in the breakdown? → A: Store a name or nickname only.
- Q: Should the saved local currency be selected from a list of standard currencies, or should the app support only one specific currency? → A: Select one currency from a list of standard currencies.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Configure Payment and Accounts (Priority: P1)

As a user, I want to save the fixed USD amount I receive per payment and the fixed USD distribution for each recipient account, so I do not have to re-enter those settings for every payment.

**Why this priority**: These settings define the exchange rate and distribution rules needed for every breakdown.

**Independent Test**: Configure the payment amount and recipient accounts, close and reopen the application, and verify the saved settings are available for a calculation.

**Acceptance Scenarios**:

1. **Given** no payment settings exist, **When** I enter a positive USD payment amount and add recipient accounts with positive USD distribution amounts, **Then** the application saves and displays those settings.
2. **Given** saved settings exist, **When** I reopen the application, **Then** the payment amount and recipient account settings are retained.
3. **Given** I change the payment amount or an account's distribution, **When** I save valid settings, **Then** future breakdowns use the updated values.
4. **Given** the combined recipient distributions exceed the configured USD payment amount, **When** I attempt to save the settings, **Then** the application identifies the invalid total and does not accept an unusable configuration.
5. **Given** a saved recipient account, **When** I edit or remove it and save valid settings, **Then** future breakdowns reflect the updated account list and distributions.
6. **Given** a missing, non-numeric, zero, or negative payment amount or recipient distribution, **When** I attempt to save the settings, **Then** the application identifies the invalid value and does not save the invalid settings.
7. **Given** I select one currency from the application's list of standard currencies, **When** I save the settings, **Then** the application retains that currency and uses its smallest unit for all subsequent breakdowns.
8. **Given** I configure a recipient account, **When** I review the settings or a breakdown, **Then** the recipient is identified by its saved name or nickname without displaying a bank account number.
9. **Given** I save valid payment, currency, and recipient settings, **When** the application stores them, **Then** it writes them to a JSON configuration file in the same directory as the application executable and reloads them from that file on the next launch.
10. **Given** I review a payment breakdown, **When** transfer information is displayed, **Then** recipient names, transfer amounts, and the primary-account remainder use a font size of at least 20 points.
11. **Given** the settings file is unreadable, malformed, unsupported, or contains invalid settings, **When** the application loads settings, **Then** it shows an actionable error and offers retry, exit without changing the file, or replacement with newly entered valid settings after explicit acknowledgment. The file remains unchanged unless replacement is acknowledged and successfully saved. A failed save never claims success and preserves the previous settings file.

---

### User Story 2 - Calculate a Payment Breakdown (Priority: P1)

As a user, I want to enter the local-currency amount received in my primary account and see how much to transfer to each configured account, so I can follow the same USD-based distribution for each payment and leave the remainder in the primary account.

**Why this priority**: Producing an accurate, reconcilable breakdown is the primary purpose of the application.

**Independent Test**: With valid saved settings, enter a positive received amount and verify the inferred exchange rate, each recipient amount, and the primary-account remainder against the defined calculation.

**Acceptance Scenarios**:

1. **Given** a configured USD payment amount and recipient accounts, **When** I enter a positive local-currency amount received, **Then** the application divides the received amount by the configured USD payment amount and rounds the resulting local-currency-per-USD rate to four decimal places.
2. **Given** a rate rounded to four decimal places, **When** the application calculates the breakdown, **Then** each recipient's local-currency transfer equals its configured USD distribution multiplied by that rounded rate, rounded to the local currency's smallest unit.
3. **Given** calculated recipient transfers, **When** the breakdown is displayed, **Then** the primary-account remainder is the received amount minus the rounded recipient transfers, and the displayed amounts add up exactly to the amount received.
4. **Given** recipient distributions total exactly the configured USD payment amount, **When** a breakdown is calculated, **Then** the primary-account remainder is zero.
5. **Given** no recipient accounts are configured, **When** I calculate a breakdown, **Then** the full received amount remains in the primary account.
6. **Given** a missing, non-numeric, zero, or negative received amount, or no valid saved payment amount, **When** I attempt to calculate, **Then** the application explains what must be corrected and does not show a valid breakdown.
7. **Given** I have calculated a breakdown, **When** I review the results, **Then** the application has not initiated any bank transfer.

### Edge Cases

- A missing, zero, negative, or non-numeric USD payment amount or received amount is rejected with a clear explanation; no breakdown is presented as valid.
- A recipient account with a missing, zero, negative, non-numeric, or more-than-two-decimal USD distribution is rejected with a clear explanation.
- A payment amount with more than two fractional digits is rejected rather than silently rounded.
- Recipient names are trimmed of surrounding whitespace when saved; entered capitalization is preserved for display. Duplicate detection compares the trimmed names using ordinal case-insensitive comparison, so names that differ only by case or surrounding whitespace cannot be saved.
- A change to the configured payment amount that makes the combined recipient distributions exceed it cannot be saved until the settings are corrected.
- Recipient transfers are rounded to the local currency's smallest unit with midpoint values away from zero; the primary account retains any nonnegative remainder so the total exactly reconciles.
- If independently rounded recipient transfers exceed the received amount, sort by transfer amount descending (configured recipient order breaks ties), then reduce each in that order by the lesser of its amount or the remaining excess, in smallest currency units, until the excess is eliminated. Identify any adjusted transfer; no transfer or remainder may be negative.
- When recipient distributions equal the payment amount, the primary account receives no remainder; a negative remainder is never allowed.
- All amounts in a single calculation use the same local currency. The received amount MUST have no more fractional digits than that currency's smallest unit; excess precision is rejected, not rounded. The user is responsible for entering the amount actually received; the application does not retrieve an external exchange rate.
- If saved settings are unreadable, malformed, use an unsupported schema version, or fail validation, the application offers retry, exit without file changes, or explicit replacement with newly entered valid settings after user acknowledgment; it never replaces the file automatically. A failed save leaves the prior file unchanged.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Users MUST be able to configure and save the fixed USD amount received per payment. The amount MUST be positive and have no more than two fractional digits; values with additional fractional digits MUST be rejected, not rounded.
- **FR-002**: Users MUST be able to add, edit, and remove recipient entries, each identified by a unique name or nickname and a positive fixed USD distribution amount with no more than two fractional digits; values with additional fractional digits MUST be rejected, not rounded. The application MUST trim surrounding whitespace from recipient names when saving, preserve entered capitalization for display, and enforce uniqueness using ordinal case-insensitive comparison of the trimmed names. Empty or whitespace-only names MUST be rejected. The application MUST NOT require or store bank account numbers.
- **FR-003**: The application MUST retain the payment amount, recipient account settings, and one configured local currency between application sessions.
- **FR-004**: The application MUST accept the local-currency amount received in the primary account for each calculation and use the configured local currency consistently.
- **FR-005**: The application MUST derive the local-currency-per-USD exchange rate by dividing the received amount by the configured USD payment amount and rounding the result to four decimal places; midpoint values MUST round away from zero.
- **FR-006**: The application MUST calculate each recipient's initial local-currency transfer by multiplying its configured USD distribution by the exchange rate rounded to four decimal places, rounding to the selected currency's smallest unit with midpoint values away from zero. If reconciliation adjusts a transfer, FR-011 defines the final suggested amount.
- **FR-007**: The application MUST calculate the primary-account remainder as the received amount minus the sum of the final suggested recipient transfers.
- **FR-008**: The application MUST display the derived rate, each recipient account and transfer amount, and the primary-account remainder together as one breakdown.
- **FR-009**: The application MUST ensure that the recipient USD distributions total no more than the configured USD payment amount, and MUST prevent saving settings that violate this rule.
- **FR-010**: The application MUST reject missing, non-numeric, zero, or negative payment amounts, received amounts, and recipient distributions, and MUST explain which value needs correction.
- **FR-011**: The application MUST ensure final suggested recipient transfers plus the primary-account remainder equal the received amount exactly, with no negative transfer or remainder. If independently rounded transfers exceed the received amount, the application MUST sort them by amount descending, breaking ties by configured account order, and reduce each in that order by the lesser of its current amount or the remaining excess, in smallest currency units, until the excess is eliminated. The application MUST identify any adjusted transfer in the displayed breakdown.
- **FR-012**: The application MUST allow a calculation with no recipient accounts, assigning the entire received amount to the primary account.
- **FR-013**: The application MUST calculate a breakdown only; it MUST NOT initiate or represent that it has initiated a bank transfer.
- **FR-014**: Users MUST be able to select and save one local currency from the supported standard currencies EUR and VES. Both currencies use two fractional digits for the smallest unit in this release. The application MUST use the selected currency to label amounts and determine rounding in every breakdown.
- **FR-015**: The application MUST save and load payment, currency, and recipient settings in a JSON file located in the same directory as the application executable.
- **FR-016**: The application MUST display recipient names, recipient transfer amounts, and the primary-account remainder at a font size of at least 20 points.
- **FR-017**: If the settings file cannot be read, parsed, has an unsupported schema version, or contains invalid settings, the application MUST show an actionable error and offer retry, exit without changing the file, or replacement with newly entered valid settings after explicit acknowledgment. The file MUST remain unchanged unless the user acknowledges replacement and the replacement is successfully saved. A failed save MUST preserve the previous file and MUST NOT be reported as successful.

### Key Entities

- **Payment Setting**: The fixed USD amount received for one payment; used as the denominator to infer that payment's local-currency-per-USD rate.
- **Local Currency Setting**: The single currency selected from the application's list of standard currencies, used to label received and calculated amounts and determine the smallest unit for rounding.
- **Recipient Account**: A transfer recipient identified in the application by a user-provided name or nickname, with a configured fixed USD distribution per payment; bank account numbers are not stored.
- **Payment Breakdown**: A calculation for one received local-currency amount, containing the inferred rate, rounded local-currency transfer amounts for recipient accounts, and the remainder assigned to the primary account.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: With valid settings already loaded and the calculation screen open, a user can begin entering the received amount and see the complete breakdown within 30 seconds; measure from the first received-amount input to display of the complete result.
- **SC-002**: In 100% of valid calculations, recipient transfer amounts plus the primary-account remainder equal the received amount to the local currency's smallest unit.
- **SC-003**: In 100% of valid calculations, the displayed exchange rate equals the received local-currency amount divided by the configured USD payment amount and rounded to four decimal places; this rounded rate is the rate used to calculate transfers.
- **SC-004**: After successfully saving settings and reopening the application, 100% of payment, currency, and recipient settings are restored from the JSON file beside the executable.
- **SC-005**: Users can identify each recipient's final suggested transfer amount, any rounding adjustment, and the primary-account remainder from a single displayed breakdown without performing a separate manual calculation.
- **SC-006**: Every displayed recipient name, final suggested transfer amount, and primary-account remainder uses a font size of at least 20 points.

## Assumptions

- The configured USD payment amount is the fixed amount for one payment and remains unchanged until the user updates it.
- Every recipient distribution is a fixed USD amount per payment; the primary account is not a recipient distribution and retains the remainder.
- The user selects one local currency from the application's list of standard currencies; the received amount and all resulting transfers use that currency for every calculation.
- The exchange rate is inferred separately for each payment from its received local-currency amount; no external rate source or currency conversion service is required.
- Recipient distributions are not percentages. Their combined USD amount may equal or be less than the configured USD payment amount, but may not exceed it.
- Currency amounts are rounded to the local currency's smallest unit, and any rounding difference is assigned to the primary-account remainder.
- The application provides a calculation for the user and does not connect to bank accounts or execute transfers.
- Recipient names or nicknames are sufficient for the user's manual transfer workflow; bank account numbers are neither needed nor stored.
- Past breakdown history is not required; only the reusable payment and recipient account settings are retained.
- The executable directory is writable by the user running the application; if it is not, the application reports the storage error rather than silently using another location.
- The supported currency set is limited to VES and EUR.
