=== HDWebmobile Data Privacy Requests ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: gdpr, privacy, data export, data erasure, personal data
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Let customers request an export or erasure of their personal data from My Account, handled through the privacy request tools built into WordPress.

== Description ==

HDWebmobile Data Privacy Requests adds "Request data export" and "Request account erasure" buttons to a logged-in customer's My Account dashboard. Every request is filed through WordPress's own core personal-data request system -- this plugin does not reimplement export or erasure itself.

= Key Features =
* "Request data export" and "Request account erasure" buttons on My Account
* A list of the customer's own past requests and their status
* Reuses WordPress's own core Export/Erase Personal Data admin screens -- nothing new for the store owner to learn

= Technical & Security Highlights =
* **Requests only for your own account.** A logged-in customer can only file a request for their own account email. There is no email field to type someone else's address into.
* **WordPress confirmation flow.** Every export or erasure still goes through WordPress core's confirmation email.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Logged-in customers only -- guests should use WordPress's own default admin-initiated privacy request tools
* Does not change what data WooCommerce exports/erases -- that's still governed by WooCommerce's and WordPress's own core exporters/erasers

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-data-privacy-requests/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-data-privacy-requests/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-data-privacy-requests` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Customers will see the new buttons on their My Account dashboard immediately.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
It does not change the Cart or Checkout, so it works with either.

= Will it work with my theme? =
It uses WooCommerce's My Account area and order emails, which every WooCommerce-compatible theme supports, classic or block.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Customer requests their data =
From My Account, they click "Request data export" or "Request account erasure".

= 2. They confirm by email =
WordPress's own confirmation email is sent to their account address.

= 3. You action it as usual =
Review and complete the request from the standard Tools > Export Personal Data / Erase Personal Data screens.

== Screenshots ==

1. The request buttons on My Account.

== Changelog ==

= 1.0.0 =
* Initial release: My Account data export/erasure requests, always scoped to the requester's own account, filed through WordPress's own core privacy-request system.
