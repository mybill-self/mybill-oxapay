# OxaPay for MyBill

Crypto payments (USDT, BTC, ETH and more) through OxaPay, confirmed by signed webhook and a status check.

This is the official OxaPay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- OxaPay website: https://oxapay.com
- OxaPay API documentation: https://docs.oxapay.com

## What it does

- Signed webhook notifications

## Supported currencies

USD

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **OxaPay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the OxaPay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Merchant API Key | password | Yes |
| Network fee paid by | select | No |
| Accept underpayment up to (%) | text | No |
| Mixed payment | select | No |
| Invoice lifetime (minutes) | text | No |

- **Accept underpayment up to (%)** — From 0 to 60. 0 means the full amount must be paid.
- **Mixed payment** — Lets the customer pay the rest of an underpaid invoice with another coin.
- **Invoice lifetime (minutes)** — From 15 to 2880. Default 60.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-oxapay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
