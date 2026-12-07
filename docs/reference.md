# OxaPay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `oxapay`
- Class: `Modules\PaymentGateways\Oxapay\OxapayGateway`
- Installed path: `modules/payment-gateways/oxapay/OxapayGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_key` (password), required — Merchant API Key
- `fee_paid_by_payer` (select) — Network fee paid by
- `under_paid_coverage` (text) — Accept underpayment up to (%). From 0 to 60. 0 means the full amount must be paid.
- `mixed_payment` (select) — Mixed payment. Lets the customer pay the rest of an underpaid invoice with another coin.
- `lifetime` (text) — Invoice lifetime (minutes). From 15 to 2880. Default 60.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
