# DirectAdmin for MyBill

DirectAdmin server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages, change passwords, report usage and sign in to the control panel, automatically.

This is the official DirectAdmin server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Change passwords
- Report disk and bandwidth usage
- Single sign-on into the control panel

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **DirectAdmin** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the DirectAdmin credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| DirectAdmin Package | text | Yes |
| IP address (blank = first shared IP) | text | No |

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-directadmin/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
