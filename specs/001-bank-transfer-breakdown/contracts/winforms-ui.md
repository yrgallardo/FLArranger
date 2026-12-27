# WinForms User Interface Contract

**Feature**: [Bank Transfer Breakdown](../spec.md)

This contract defines observable user-facing behavior; it does not prescribe form layout implementation.

## Configuration

- The user can enter and save a positive USD payment amount with at most two fractional digits; additional precision is rejected rather than rounded.
- The user can select and save EUR or VES; both currencies use two fractional digits.
- The user can add, edit, remove, and order recipient entries. Each entry has a nonempty name/nickname and a positive USD distribution with at most two fractional digits. Names are trimmed when saved, retain their entered capitalization for display, and are unique under ordinal case-insensitive comparison after trimming; no bank account number is requested or shown.
- The application rejects invalid fields and a combined USD distribution greater than the configured USD payment, identifies the value to correct, and does not report invalid settings as saved.
- Successful settings persist in `settings.json` beside the executable and are available after restart.
- If the settings file is missing on first run, guide the user to configure valid settings. If it is unreadable, malformed, uses an unsupported schema version, or contains invalid settings, offer retry, exit without changing the file, or replacement with newly entered valid settings after explicit acknowledgment. Do not modify the file unless replacement is acknowledged and successfully saved. Save failures show an actionable error, preserve the previous file, and do not claim success.

## Breakdown

- The user enters a positive amount received in the configured local currency with no more fractional digits than that currency supports and requests a calculation; excess precision is rejected rather than rounded.
- The application displays in one result view: the received amount and currency, the inferred local-currency-per-USD rate rounded to four decimal places, each recipient nickname and final suggested transfer amount, any rounding adjustment, and the primary-account remainder.
- Every recipient name, recipient transfer amount, and primary-account remainder is displayed using a font size of at least 20 points. The form must make these values readable without clipping at common Windows display scaling; scroll or resize content rather than reducing those values below the minimum.
- Values are calculated from the four-decimal exchange rate, rounded to the selected currency's smallest unit with midpoint values away from zero, and reconciled so final suggested recipient transfers plus the primary remainder equal the received amount and no amount is negative.
- The application only presents instructions/calculations. It does not contact a bank or initiate a transfer.

## Interaction and error behavior

- All inputs and actions are keyboard-accessible, have meaningful accessible names, and show visible keyboard focus.
- Empty, non-numeric, zero, negative, and over-precision amounts produce clear validation feedback and no valid-looking breakdown.
- With no recipients configured, a valid calculation assigns the entire received amount to the primary account.
- The calculation screen displays the complete breakdown within 30 seconds of the user beginning to enter the received amount when valid settings are loaded; local calculation and settings operations do not block the UI thread.
