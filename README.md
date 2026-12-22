# Easy Gift Cards downloads

Easy Gift Cards by Sandia Creative sells digital WooCommerce gift cards at an amount the shopper chooses. Buyers can send a card by email with a message, or keep it in My account. Shoppers pay with a card in the block or classic checkout, and any unused credit stays on the card. Staff can find, reissue, void and adjust cards, and refund gift card purchases and spent credit from the order.

This public repository contains only the release packages and these instructions. The source code remains private.

## Install

1. Open the [latest release](https://github.com/obviouslymisfit/easy-gift-cards-downloads/releases/latest) and download `easy-gift-cards-<version>.zip`.
2. In WordPress, go to Plugins > Add New > Upload Plugin, choose the zip and activate Easy Gift Cards.
3. In WooCommerce, create a simple product, enable **Digital gift card** in its Product data panel and set the amount range.
4. Test a purchase, the gift email and a redemption before making the product available to shoppers.

Requires WordPress 7.0+, WooCommerce 11.3+ and PHP 8.3+. On a multisite network, activate it separately on each store.

## Update

Easy Gift Cards shows new versions in the normal WordPress update screens (Dashboard > Updates and the Plugins list), with their release notes, and any administrator can install them there. No account, key or token is needed.

Updates keep your gift cards, balances and settings.

## Release files

Each release contains:

- `easy-gift-cards-<version>.zip`: the plugin.
- `easy-gift-cards-update.json`: version information that installed copies of Easy Gift Cards read to find updates.

Only stable releases are offered as updates.

## License

GPLv2 or later.
