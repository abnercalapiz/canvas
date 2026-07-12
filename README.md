# Canvas

A maintained fork of the WooThemes Canvas WordPress theme with PHP 8.1 compatibility fixes.

- **Current version:** 5.12.4
- **Upstream version:** WooThemes Canvas 5.11.3 (final release, 2016-10-21)
- **License:** GNU General Public License v2.0 (see `license.txt`)
- **Original author:** WooThemes (https://woocommerce.com/), 2009–2016
- **Maintained by:** [Jezweb](https://www.jezweb.com.au/) — distributed via [JezPress](https://jezpress.com/)

## What this fork is for

WooThemes Canvas was retired in 2016 and has not received PHP compatibility updates since. This fork keeps the theme runnable on modern PHP without changing its features or design.

It is maintained by [Jezweb](https://www.jezweb.com.au/) for use on client sites that still depend on Canvas, and published through the [JezPress](https://jezpress.com/) plugin and theme distribution service.

## Recent changes

### 5.12.4

- Raised the minimum PHP requirement to **8.1** (`Requires PHP: 8.1`) and bumped `Tested up to` to WordPress 7.0. Verified running on PHP 8.4 + WordPress 7.0 (marinebarbecues.com.au). No functional code changes. **Note:** WordPress will no longer offer Canvas updates to sites running PHP 7.4 or 8.0 — the theme code still runs there, but those versions are below the declared supported floor.

### 5.12.3

- Compatibility re-confirmation, no functional code changes. Canvas is compatible with PHP 8.0 and 8.1 (the fixes for this landed in 5.12.0–5.12.1). Refreshes update metadata and re-confirms PHP 8.0/8.1 support via the JezPress updater. PHP 8.2+ loads but is not yet fully audited.

### 5.12.2

- Added JezPress auto-update support. The theme now checks `updates.jezpress.com` and surfaces theme updates in **Appearance → Themes**, using the [Plugin Update Checker](https://github.com/YahnisElsts/plugin-update-checker) library (v5.5, MIT). Wired in `functions.php`; no licence key required.

### 5.12.1

PHP 8.1 deprecation fix:

- `woo_remove_dropcap_from_excerpts()` in `functions/admin-shortcodes.php` now guards `$post instanceof WP_Post` before reading `$post->post_excerpt`. Silences the "Attempt to read property on null" warning that fired during WP-CLI `wc product list` and similar contexts where `global $post` is unset. Behaviour preserved.

### 5.12.0

PHP 8.1 compatibility:

- Replaced removed `create_function()` with closures in the seven Woo widget registrations (AdSpace, BlogAuthorInfo, Component, Embed, Flickr, Subscribe, WooTabs).
- Removed redundant `&$this` references in array callables (`wootumblog_postformat`, `woo-hooks` class). No behaviour change; silences PHP 8.x deprecation noise.

See `changelog.txt` for the full history including all upstream WooThemes releases.

## Installation

1. Download the repository as a zip (or `git clone` and zip the working tree).
2. In WordPress admin: **Appearance → Themes → Add New → Upload Theme**.
3. Activate.

Tested under WordPress 7.0 on PHP 8.4.

## Compatibility status

Minimum supported PHP is **8.1** (`Requires PHP: 8.1`). The theme code still runs on 7.4/8.0, but those are below the declared floor and WordPress will not offer updates on them.

| PHP version | Status |
|---|---|
| 7.4 / 8.0 | Runs, but below the supported floor (no updates offered) |
| 8.1 | Supported (minimum) |
| 8.2 / 8.3 | Compatible |
| 8.4 | Verified working (marinebarbecues.com.au, WordPress 7.0) |

## Known limitations

- No active feature development. This fork is maintenance-only.
- Some integrations (Flickr widget, third-party shortcodes) target APIs that have since been retired upstream and may no longer function regardless of theme version.
- The theme was originally a commercial WooThemes product; it is redistributed here under its declared GPL v2 license.

## Reporting issues

Open an issue at https://github.com/abnercalapiz/canvas/issues with the PHP version, WordPress version, and a minimal reproduction. PRs for further compatibility fixes are welcome.
