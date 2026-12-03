---
description: 'Fix the WPLytic update error "File integrity check failed. Update process stopped." and other reasons why an update stops.'
---

# Updating fails

Known reasons why a WPLytic update stops, and how to fix each one.

## File integrity check failed

The update stops with a message like this:

```
Warning: file_get_contents(https://raw.githubusercontent.com/WPLytic/update-integrity-check/master/v2/latest-version-hash-wp?token=1734455519):
Failed to open stream: HTTP request failed! HTTP/1.1 404 Not Found in /var/www/wp-content/plugins/wp-wplytic/wplytic/server/helpers/update/update.php on line 102
Expected hash:
Remote hash: c336aecf77044d8a56004e226f1a3c896ec4c8d541b1cc10e8adebdabe9eaf34
File integrity check failed. Update process stopped.
```

### Why this happens

For security, the updater checks each downloaded update file against the integrity hash for that version. The hashes are published in a GitHub repository. If the two hashes are different, the updater stops.

GitHub changed how it delivers the files of that repository. If your WPLytic copy still reads the hash from the old address, the request returns 404 Not Found. The expected hash stays empty and the check fails.

### Fix

Change the address of the integrity check in the updater:

1. Open the file `server/helpers/update/update.php` in the WPLytic plugin folder. The warning shows the full path, for example `/var/www/wp-content/plugins/wp-wplytic/wplytic/server/helpers/update/update.php`.
2. Find this line (line 72 or near it):

   ```
   $HASH_CHECK_URL = 'https://raw.githubusercontent.com/WPLytic/update-integrity-check/master/v2/latest-version-hash';
   ```

3. Replace it with this line:

   ```
   $HASH_CHECK_URL = 'https://wplytic.github.io/update-integrity-check/v2/latest-version-hash';
   ```

4. Save the file and click **Update now** again.

## Your support period has expired

Downloading updates needs a license with an active support period. If the updater says that your support has expired, renew it from the same page, then update again.

## Updating to WPLytic 4

WPLytic 4 needs 64-bit PHP 8.3 or later, and MySQL 8.0 or later or MariaDB 10.7 or later. Check your server before you update, then follow [Updating WPLytic](../guides/updating-wplytic.md) to the end, including **Complete update**.

If your problem is not in this list, see [Support](../extras/support.md).
