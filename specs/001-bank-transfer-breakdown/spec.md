# Feature Specification: Bank Transfer Breakdown

**Feature Branch**: `001-bank-transfer-breakdown`

**Created**: 2026-12-27

**Status**: Draft

**Input**: User description: "Build a desktop application that converts an amount received in local currency in the primary bank account into a per-bank-account transfer breakdown. Each bank account has a distribution setting expressed as a fixed USD amount so the app must allow the configuration of those accounts to avoid doing it every single time. The remaining will stay in the primary account. The USD amount received per payment is fixed until the salary changes, so the app must allow the configuration of this value, and to obtain the exchange rate to use in the conversion process, must divide the amount received with the pre-configured value and allocate local-currency transfers to each account according to its USD setting."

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

---

### User Story 2 - Calculate a Payment Breakdown (Priority: P1)

As a user, I want to enter the local-currency amount received in my primary account and see how much to transfer to each configured account, so I can follow the same USD-based distribution for each payment and leave the remainder in the primary account.

**Why this priority**: Producing an accurate, reconcilable breakdown is the primary purpose of the application.

**Independent Test**: With valid saved settings, enter a positive received amount and verify the inferred exchange rate, each recipient amount, and the primary-account remainder against the defined calculation.

**Acceptance Scenarios**:

1. **Given** a configured USD payment amount and recipient accounts, **When** I enter a positive local-currency amount received, **Then** the application derives the local-currency-per-USD rate by dividing the received amount by the configured USD payment amount rounded to 4 decimals.
2. **Given** a derived rate, **When** the application calculates the breakdown, **Then** each recipient's local-currency transfer equals its configured USD distribution multiplied by that rate, rounded to 2 decimals.
3. **Given** calculated recipient transfers, **When** the breakdown is displayed, **Then** the primary-account remainder is the received amount minus the rounded recipient transfers, and the displayed amounts add up exactly to the amount received.
4. **Given** recipient distributions total exactly the configured USD payment amount, **When** a breakdown is calculated, **Then** the primary-account remainder is zero.
5. **Given** no recipient accounts are configured, **When** I calculate a breakdown, **Then** the full received amount remains in the primary account.
6. **Given** a missing, non-numeric, zero, or negative received amount, or no valid saved payment amount, **When** I attempt to calculate, **Then** the application explains what must be corrected and does not show a valid breakdown.
7. **Given** I have calculated a breakdown, **When** I review the results, **Then** the application has not initiated any bank transfer.

### Edge Cases

- A missing, zero, negative, or non-numeric USD payment amount or received amount is rejected with a clear explanation; no breakdown is presented as valid.
- A recipient account with a missing, zero, negative, or non-numeric USD distribution is rejected with a clear explanation.
- A change to the configured payment amount that makes the combined recipient distributions exceed it cannot be saved until the settings are corrected.
- Rounding of recipient transfers uses the local currency's smallest unit; the primary account retains any rounding difference so the total exactly reconciles.
- When recipient distributions equal the payment amount, the primary account receives no remainder; a negative remainder is never allowed.
- All amounts in a single calculation use the same local currency. The user is responsible for entering the amount actually received; the application does not retrieve an external exchange rate.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Users MUST be able to configure and save the fixed USD amount received per payment.
- **FR-002**: Users MUST be able to add, edit, and remove recipient bank accounts and their fixed USD distribution amounts.
- **FR-003**: The application MUST retain the payment amount and recipient account settings between application sessions.
- **FR-004**: The application MUST accept the local-currency amount received in the primary account for each calculation.
- **FR-005**: The application MUST derive the local-currency-per-USD exchange rate by dividing the received amount by the configured USD payment amount.
- **FR-006**: The application MUST calculate each recipient's local-currency transfer from its configured USD distribution and the derived rate.
- **FR-007**: The application MUST calculate the primary-account remainder as the received amount minus all rounded recipient transfers.
- **FR-008**: The application MUST display the derived rate, each recipient account and transfer amount, and the primary-account remainder together as one breakdown.
- **FR-009**: The application MUST ensure that the recipient USD distributions total no more than the configured USD payment amount, and MUST prevent saving settings that violate this rule.
- **FR-010**: The application MUST reject missing, non-numeric, zero, or negative payment amounts, received amounts, and recipient distributions, and MUST explain which value needs correction.
- **FR-011**: The application MUST round recipient transfer amounts to the local currency's smallest unit and ensure the recipient transfers plus primary-account remainder equal the received amount exactly.
- **FR-012**: The application MUST allow a calculation with no recipient accounts, assigning the entire received amount to the primary account.
- **FR-013**: The application MUST calculate a breakdown only; it MUST NOT initiate or represent that it has initiated a bank transfer.

### Key Entities

- **Payment Setting**: The fixed USD amount received for one payment; used as the denominator to infer that payment's local-currency-per-USD rate.
- **Recipient Account**: A bank account designated to receive a configured fixed USD distribution per payment.
- **Payment Breakdown**: A calculation for one received local-currency amount, containing the inferred rate, rounded local-currency transfer amounts for recipient accounts, and the remainder assigned to the primary account.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: After initial setup, a user can produce a breakdown from a received amount in 30 seconds or less.
- **SC-002**: In 100% of valid calculations, recipient transfer amounts plus the primary-account remainder equal the received amount to the local currency's smallest unit.
- **SC-003**: In 100% of valid calculations, the displayed exchange rate equals the received local-currency amount divided by the configured USD payment amount, to the displayed precision.
- **SC-004**: After saving settings and reopening the application, 100% of the saved payment and recipient account values remain available.
- **SC-005**: Users can identify each recipient's transfer amount and the primary-account remainder from a single displayed breakdown without performing a separate manual calculation.

## Assumptions

- The configured USD payment amount is the fixed amount for one payment and remains unchanged until the user updates it.
- Every recipient distribution is a fixed USD amount per payment; the primary account is not a recipient distribution and retains the remainder.
- The received amount and all resulting transfers use one local currency for a given calculation. The user knows that currency and enters its amount as received.
- The exchange rate is inferred separately for each payment from its received local-currency amount; no external rate source or currency conversion service is required.
- Recipient distributions are not percentages. Their combined USD amount may equal or be less than the configured USD payment amount, but may not exceed it.
- Currency amounts are rounded to the local currency's smallest unit, and any rounding difference is assigned to the primary-account remainder.
- The application provides a calculation for the user and does not connect to bank accounts or execute transfers.
- Past breakdown history is not required; only the reusable payment and recipient account settings are retained.
