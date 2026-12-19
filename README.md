# EarnZone Android starter

A small Android starter project for the EarnZone demo.

## Current demo features
- EarnZone home screen
- Demo points balance
- Demo daily bonus and quiz buttons
- Withdrawal information screen text

## Important: not a live earning or payment app
This starter does **not** connect to an ad network, backend, bKash, or Nagad. Demo points have no cash value. Do not promise users guaranteed earnings.

Before real launch, the owner must arrange:
1. A secure backend and database with user accounts and transaction ledger.
2. Approved ad-network integration and policy-compliant reward flows.
3. Approved bKash/Nagad merchant or disbursement API access.
4. Server-side fraud checks, payout approval, privacy policy, terms, and support.
5. A transparent calculation of rewards based on actual eligible net revenue.

Planned business rules (not implemented): owner share 20%, user reward pool 80%, minimum withdrawal BDT 50, payout methods bKash and Nagad.

## Build from GitHub Actions
Push this project to the repository's `main` branch. GitHub Actions will run `gradle assembleDebug` and upload the debug APK as an artifact in the workflow run.
