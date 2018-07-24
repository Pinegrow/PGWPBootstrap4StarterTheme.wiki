WooCommerce integration is based on the [official WooCommerce documentation](https://docs.woocommerce.com/document/third-party-custom-theme-compatibility/).

The ST2 make use of the **woocommerce_content()** inside a dedicated **woocommerce.html** template (which is exported as woocommerce.php) and a customized version of the WooCommerce templates parts (that uses bootstrap 4 styles) directly forked from the [Understrap project](https://github.com/understrap/understrap/tree/master/woocommerce).

**IMPORTANT**: While an easy catch-all solution, it does have a drawback in that this template is used for all WooCommerce taxonomies (product categories, etc.) and post types (product archives, single product pages) and **allowing the use of Hooks is high in the ST2 roadmap**.

## How-to tweak WooCommerce?
The specific (and Bootstrap customized) WooCommerce templates parts are available from the woocommerce folder.

**IMPORTANT**: There is currently no specific helper nor visual feature related to WooCommerce included within Pinegrow or in the ST2 so reading the official [WooCommerce Documentation](https://docs.woocommerce.com/documentation/plugins/woocommerce/woocommerce-codex/) + hand coding is the only way to go if you want to really customize the look and feel of the different template parts.

> This folder is a complete fork of the WooCommerce integration from the [Understrap theme](https://github.com/understrap/understrap/tree/master/woocommerce).

## How-to customize WooCommerce General styles?
WooCommerce general styles are available from the **woocommerce.scss** file that you can edit/modify from Pinegrow.

