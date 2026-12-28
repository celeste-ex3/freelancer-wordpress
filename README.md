# Freelancer WordPress Project

Local WordPress project using the Freeio theme.

## Repository contents

- WordPress core files
- The Freeio theme
- Active plugins
- Media files used by the site
- A sanitized content export in `database/content.sql`

## Not included

- `wp-config.php` and database credentials
- Backups and migration archives
- Cache and temporary files
- Old plugin and theme copies
- Updraft backups

## Local setup

1. Install WordPress locally with MySQL.
2. Copy `wp-config-sample.php` to `wp-config.php` and set local database credentials.
3. Import `database/content.sql`.
4. Update the site and media URLs in WordPress if needed.
5. Activate the Freeio theme and required plugins.
