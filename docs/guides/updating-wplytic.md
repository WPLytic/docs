---
description: Update WPLytic from Settings > Updates, then click Complete update to upgrade the database. Before WPLytic 4, check the PHP and database requirements and back up.
---

# Updating WPLytic

WPLytic comes with an automatic updater system. You will be notified when a new version is released.

## Before you update to WPLytic 4

WPLytic 4 is a major update. It needs 64-bit PHP 8.3 or later, and MySQL 8.0 or later or MariaDB 10.7 or later (see [Requirements](./installing-wplytic.md#requirements)).

- Back up your database and your WordPress files.
- Test the update on a copy of your site first.

The update includes country-level location data. For city-level locations, download the city database in **Settings** after the update.

## How to update

1. Open WPLytic and go to **Settings > Updates**. Set your license key (product code) if it is not set yet.
2. Click **Update now** and keep the page open until the updater finishes.
3. Sign in with your WordPress administrator account or your WPLytic account, then click **Complete update** to upgrade the database.

![Updates tab with the View changelog and Update now buttons and the license key status](</img/image (3).png>)

Downloading updates needs a license with an active support period. If the updater says that your support has expired, you can renew it from the same page.

If the update stops with "File integrity check failed", see [Updating fails](../troubleshoot/updating-fails.md).
