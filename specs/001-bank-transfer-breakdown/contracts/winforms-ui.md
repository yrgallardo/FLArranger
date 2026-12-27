# WinForms User Interface Contract

**Feature**: [Bank Transfer Breakdown](../spec.md)

This contract defines observable user-facing behavior; it does not prescribe form layout implementation.

## Configuration

- The user can enter and save the positive USD amount received per payment.
- The user can select and save one local currency from the supported standard-currency list.
- The user can add, edit, remove, and order recipient entries. Each entry has a name/nickname and positive USD distribution; no bank account number is requested or shown.
- The application rejects invalid fields and a combined USD distribution greater than the configured USD payment, identifies the value to correct, and does not report invalid settings as saved.
- Successful settings persist in `settings.json` beside the executable and are available after restart.
- If the settings file is missing on first run, guide the user to configure valid settings. If the file is unreadable, invalid, or cannot be saved, show an actionable error and do not silently overwrite, redirect, or claim success.

## Breakdown

- The user enters the positive amount received in the configured local currency and requests a calculation.
- The application displays in one result view: the received amount and currency, the inferred local-currency-per-USD rate rounded to four decimal places, each recipient nickname and rounded transfer amount, and the primary-account remainder.
- Every recipient name, recipient transfer amount, and primary-account remainder is displayed using a font size of at least 20 points. The form must make these values readable without clipping at common Windows display scaling; scroll or resize content rather than reducing those values below the minimum.
- Values are calculated from the four-decimal exchange rate, rounded to the selected currency's smallest unit, and reconciled so recipient transfers plus the primary remainder equal the received amount and the remainder is never negative.
- The application only presents instructions/calculations. It does not contact a bank or initiate a transfer.

## Interaction and error behavior

- All inputs and actions are keyboard-accessible, have meaningful accessible names, and show visible keyboard focus.
- Empty, non-numeric, zero, and negative amounts produce clear validation feedback and no valid-looking breakdown.
- With no recipients configured, a valid calculation assigns the entire received amount to the primary account.
- Long-running work must not block the UI; for this local calculation/settings scope, completion and errors are shown directly and promptly.
