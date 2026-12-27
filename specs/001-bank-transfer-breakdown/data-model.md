# Data Model: Bank Transfer Breakdown

**Feature**: [Bank Transfer Breakdown](./spec.md)

## Persisted settings document

The application stores a versioned JSON document named `settings.json` in the executable directory (`AppContext.BaseDirectory`). These values are reusable configuration, not payment history.

### AppSettings

- `schemaVersion` — required positive integer used to identify the document format.
- `usdPaymentAmount` — required positive decimal amount for one payment, in USD.
- `localCurrencyCode` — required standard currency code selected by the user.
- `recipients` — ordered list of recipient settings; may be empty.

**Validation**: Reject missing or malformed required values, non-positive payment amounts, and unsupported currency codes. When the document cannot be read or parsed, show a clear error and preserve the file; do not replace it silently with defaults. A missing file indicates first launch and can be initialized with explicit user settings.

### RecipientSetting

- `id` — stable identifier within the settings document, retained when editing the recipient.
- `name` — required user-provided display name or nickname; bank account numbers are not collected or stored.
- `usdDistributionAmount` — required positive decimal amount allocated to this recipient per payment.

**Validation**: Recipient USD amounts MUST sum to no more than `usdPaymentAmount`. Add, edit, remove, and reorder operations affect subsequent calculations after settings are successfully saved.

### LocalCurrency

This is a catalog value rather than duplicated user-entered data.

- `code` — standard currency code persisted as `localCurrencyCode`.
- `displayName` — user-visible currency name.
- `minorUnitDigits` — number of fractional digits for the currency's smallest unit, supplied by the selected currency catalog.

The catalog MUST have a defined list and minor-unit precision for every selectable currency. Unsupported or absent codes are invalid; the application does not retrieve currency data from a network service.

## Calculation-only data

### PaymentBreakdownInput

- `receivedLocalAmount` — positive decimal amount entered for the payment, in the configured local currency.

### PaymentBreakdown

- `receivedLocalAmount` — input amount being reconciled.
- `localCurrencyCode` — currency code from saved settings.
- `localPerUsdRate` — `receivedLocalAmount / usdPaymentAmount`, rounded to four decimal places before allocation calculations; midpoint values round away from zero.
- `recipientTransfers` — ordered results, each containing the stable recipient ID, display name, and local-currency transfer amount rounded to `minorUnitDigits` with midpoint values away from zero. If independent rounding makes the sum exceed the received amount, reduce the largest transfer(s) by the excess in minor units (ties follow configured order) until the total fits.
- `primaryRemainder` — received amount minus the sum of displayed recipient transfer amounts; MUST be non-negative and is retained in the primary account.

The breakdown is transient and not saved as historical data.

## Relationships and lifecycle

- One settings document contains exactly one payment amount, one local currency, and zero or more recipient settings.
- One breakdown uses one valid settings document and one received amount; it yields one rate, one transfer row per configured recipient, and one primary remainder.
- Saving new valid settings replaces the previous settings for future breakdowns. Existing breakdown history is out of scope.
- Saving MUST use safe replacement so an interrupted write does not leave a truncated settings file. A failed read/write MUST be reported; no success-shaped fallback is allowed.
