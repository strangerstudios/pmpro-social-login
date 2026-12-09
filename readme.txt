=== Paid Memberships Pro - Social Login Add On ===
Contributors: strangerstudios
Tags: pmpro, paid memberships pro, members, social login
Requires at least: 5.4
Tested up to: 7.2
Stable tag: 1.1.4
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Offer social login for your membership site’s checkout and log in forms. This Add On connects the Nextend Social Login plugin with your PMPro site.

== Description ==

Give members a faster, easier checkout with our Social Login Add On. Allow members to log in using their favorite social networks, making your membership sign up process seamless and hassle-free.

Requires Paid Memberships Pro and Nextend Social Login installed and activated.

== Installation ==

= Prerequisites =
1. You must have Paid Memberships Pro and Nextend Social Login (https://wordpress.org/plugins/nextend-facebook-connect/) installed and activated on your site.

= Download, Install and Activate! =
1. Download the latest version of the plugin.
1. Unzip the downloaded file to your computer.
1. Upload the /pmpro-social-login/ directory to the /wp-content/plugins/ directory of your site.
1. Activate the plugin through the 'Plugins' menu in WordPress.

== How to Use ==

1. After activation and proper configuration of your social login plugin of choice, you can navigate to the membership checkout page as a visitor to see the Social Login options. See https://www.paidmembershipspro.com/add-ons/social-login-add-on/ for application setup with social networks.
2. To hide Social Login at Membership Checkout for a specifc level, edit the Membership Level and check the box to "Hide Social Login at Checkout for this Level".
3. To set the default level to users logging in for the first time via Social Login, edit the Membership Level and check the box to "Make this the default level to users logging in for the first time via Social Login".

== Changelog ==

= 1.1.4 - 2026-12-09 =
* ENHANCEMENT: No longer recommending the Super Socializer plugin, which was closed on WordPress.org for a security issue. Sites still using Super Socializer now see an admin notice recommending Nextend Social Login. #34 (@dwanjuki)

= 1.1.3 - 2026-09-29 =
* SECURITY: Improved sanitization and escaping throughout the plugin to resolve Plugin Check security findings. #32 (@dparker1005)

= 1.1.2 - 2026-09-11 =
* SECURITY: The AJAX handler that dismisses the Social Login setup notice now verifies a nonce and requires the `manage_options` capability, and is no longer registered for logged-out requests. #31 (@flintfromthebasement)
* ENHANCEMENT: The Social Login setup notice is now only shown to users who have permission to dismiss it. #31 (@flintfromthebasement)

= 1.1.1 - 2026-04-30 =
* ENHANCEMENT: Added a documentation link to the Social Login Settings panel on the Edit Membership Level admin page. #30 (@kimcoleman)
* ENHANCEMENT: Added "Docs" and "Support" links to the plugin row meta on the Plugins admin screen. #26 (@ipokkel)
* BUG FIX: Fixed PHP notices about translations being loaded too early for the `pmpro-social-login` text domain on WordPress 6.7+. #29 (@dwanjuki)

= 1.1 - 2024-10-08 =
* ENHANCEMENT: Updated UI for compatibility with PMPro v3.1. #20 (@andrewlimaza)
* ENHANCEMENT: Improved settings UI for compatibility with PMPro admin screens. #21 (@kimcoleman)
* BUG FIX/ENHANCEMENT: Fixed issue where default level was not being assigned when using Nextend Social Login. #20 (@andrewlimaza)

= 1.0 - 2023-08-11 =
* BUG FIX/ENHANCEMENT: Updated localization and escaping of strings. #14 (@JarrydLong)
* BUG FIX/ENHANCEMENT: Updated some `<h3>` tags to `<h2>` tags for better accessibility. #17 (@ipokkel)
* BUG FIX: Fixed PHP errors when the core Paid Memberships Pro plugin is not active. #13 (@JarrydLong)
* REFACTOR: Now using `get_option()` instead of `pmpro_getOption()` to get options. #16 (@JarrydLong)

= .3 =
* ENHANCEMENT: Now supports NextEnd Social Login and Super Socializer plugins.
* CHANGE: Wordpress Social Login support is deprecated as the plugin is no longer being actively maintained. Will still use WSL for login if it's the only supported social login plugin installed.
* ADDED FILTER: Added'pmprosl_login_shortcode' filter to change the shortcode used to display social login. Takes one parameter, which is a string containing the full shortcode, including brackets.

= .2 =
* ENHANCEMENT: No longer hiding the submit button until users login or enter account fields.
* ENHANCEMENT: Now hiding the social login options and showing the default user account fields if the user submits the form and there are missing field errors.

= .1 =
* Initial commit.