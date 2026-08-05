# FreedomPay Common — Magento 2 Module

Shared library module required by the FreedomPay HPP and CitiPay HPP Magento 2 payment modules. Provides the common gateway framework, logging (with sensitive data redaction), request/response handling, and shared UI components used by both integrations.

This module does not expose a payment method on its own — it is a dependency of `freedompay/hpp` and `citipay/hpp`.

## Requirements

- Magento 2.4.x (tested on 2.4.9)
- PHP 8.1 – 8.3

## Installation

```bash
composer require freedompay/common
bin/magento module:enable Freedompay_Common
bin/magento setup:upgrade
bin/magento cache:flush
```

## Module Name

`Freedompay_Common`

## License

Dual-licensed under [OSL-3.0](LICENSE.txt) and [AFL-3.0](LICENSE_AFL.txt).
