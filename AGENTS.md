# MageSuite_NotificationDashboard

## Overview

- Module: `MageSuite_NotificationDashboard`
- Namespace: `MageSuite\NotificationDashboard`
- Package: `creativestyle/magesuite-notification-dashboard`
- GitLab repo: `magesuite/notification-dashboard`
- Project: reusable MageSuite module (optional)
- Depends on (none declared in `etc/module.xml`):
  - `MageSuite_Schedule`: runs every collector on its own cron expression (`SchedulerJobsCollector` group `notificationDashboard`)
  - `Magento_AdminNotification`: admin inbox channel
  - `Magento_Sales`, `Magento_Payment`, `Magento_Catalog`: built-in collectors
  - `Magento_Customer`: `Multiaction` grid renderer reused on the dashboard
- Admin config: MageSuite tab, section `notification_dashboard`, group `general` (default scope; subject prefix also website)
- ACL: `MageSuite_NotificationDashboard::notification_dashboard` (child of `Magento_Sales::sales`); menu under System > Notification Dashboard
- Config reader: `Helper/Configuration.php`

## Summary

Monitoring framework for shop operators: admin-defined "collectors" run on their own cron expressions, detect problems and store them as notifications shown on an admin dashboard and grid, optionally also pushed to the Magento admin inbox, e-mailed to assigned recipients (and to Slack with `magesuite-notification-dashboard-slack`) and written to `var/log/notification_dashboard.log`. It ships four generic collectors (open invoices, orders stuck in a status, stores without payment methods, enabled products without images) and an API (`NotificationManagement`, `AddNotification`, the `collectorTypes` DI argument) that other packages and projects use to add their own collector types and notifications.

## Features

### 1. Collectors, users and scheduling

- Entry:
  - `Model/Schedule/Jobs.php` + `Service/Scheduler/Processor.php`, registered in `etc/di.xml` as `MageSuite\Schedule\Model\SchedulerJobsCollector` group `notificationDashboard`
  - `Model/Collector/TypeResolver.php`, DI argument `collectorTypes` (`label`, `command`, `sortOrder`); commands extend `Model/Command/Notification/CollectAndSend.php`
- Config: `notification_dashboard/general/is_enabled`, default `1`
- DB: `notification_dashboard_collector` (type, severity, `cron_expression`, JSON `configuration`, dashboard flags, `is_static`, `additional_data`), `notification_dashboard_user` (name, email, `is_static`), `notification_dashboard_collector_user` (per-recipient channel flags `send_to_<channel>`), `notification_dashboard_notification`
- Logic:
  - `Model/ResourceModel/Cron.php` turns every enabled collector with type and cron expression into a cron job; the processor loads the collector, resolves the command by `type`, sets collector and decoded configuration, calls `execute()`
  - a type's form fieldset in `collector_form.xml` must be named like the type key; `Ui/Component/Form/FieldsetVisibility.php` shows only the fieldset of the saved type, and the controller stores the request param named after the type as `configuration` JSON (`PrepareTypeConfigurationData`)
  - `is_static` collectors and users cannot be deleted (resource models throw) and their forms are read-only; meant for entries created by data patches
  - `additional_data` is state kept by project collectors between runs (IPET-1777, e.g. previous product counts); the form never saves it, "Clean Additional Data" (IPET-1837) resets it
- Gotchas:
  - a new collector shows no type fieldset until it has been saved once with a type
  - `Processor` swallows every `LocalizedException` without logging (disabled collector, unknown type, and also a mail error thrown mid-run, which stops the remaining notifications of that run)
  - the scheduler group name `notificationDashboard` is part of the generated cron job codes

### 2. Notification sending

- Entry: `Model/Command/Notification/AddNotification.php` (save + send), `Model/NotificationManagement.php::addNotification($message, $collectorName)` (KRG-3433, moved here from notification-dashboard-importer), `Service/NotificationSender/SenderResolver.php`
- Logic:
  - every notification is logged (`notice` = info, `critical` = critical, else error)
  - admin inbox only when the collector has `add_admin_notification`
  - channels come from DI argument `channels` of `Service/NotificationSender/Channel/Resolver.php`; key `send_to_<x>` is both the `notification_dashboard_collector_user` flag column and, without the prefix, the `notification_dashboard_user` column holding the address (`send_to_email` -> `email`)
  - e-mail (`Channel/Email.php`, template `notification`, adminhtml area, default store): first recipient as To, the rest as BCC, subject = `email_subject_prefix` + title (RK-1686, to tell environments apart)
- Gotchas:
  - other packages call `AddNotification` / `CollectorRepositoryInterface` directly: `magesuite-reindex-and-cache-clear-notification`, `magesuite-notification-dashboard-slack`
  - `AddRawDataToMessage` appends `raw_data`, but nothing in this package sets it on a notification
  - the e-mail template outputs the message with `|raw`; messages may contain HTML (`<br>` in the missing-images collector)

### 3. Built-in collectors

- Entry: `Model/Command/Notification/Collector/*`, registered in `etc/di.xml` `collectorTypes`
- Logic:
  - `not_paid_invoice`: invoices in state open whose order `updated_at` lies in the window `[today - delay - period, today - delay]`
  - `not_updated_order_status`: orders with the configured status in the same `updated_at` window; the message prints `created_at`
  - `missing_payment_methods`: active stores with no active payment method
  - `products_without_images`: enabled (store 0) products without media gallery entries, filtered by `type_ids` and `excluded_skus`; one grouped notification per run (RK-2227, one mail instead of a flood)
- Gotchas:
  - date windows use `updated_at`, not invoice or order creation dates
  - `Model/ResourceModel/Product.php` uses the link field from `MetadataPool`, but hardcodes `catalog_product_entity_int` and entity type ID `4`; its status condition `cpei.value = ? = ?` works only because both placeholders get the same value

### 4. Admin UI

- Entry: route `notification_dashboard` (`etc/adminhtml/routes.xml`); controllers `Dashboard`, `Collector`, `User`, `Notification` (+ `MassAction`); UI components `collector_*`, `user_*`, `notification_listing`; `Block/Adminhtml/Dashboard.php` renders one legacy grid per collector with `visible_on_dashboard`, limited to `limit_on_dashboard` rows
- Gotchas:
  - `notification_dashboard/notification/index?collector_id=` is the per-collector filtered view linked from the dashboard
  - delete, mark-as-read, mass actions and "Clean Additional Data" also accept GET; buttons and grid actions use plain links / `deleteConfirm` without POST data

## Dead code

- `Exception/MissingCollectorConfiguration.php`: no caller found in `vendor/creativestyle` or `app/code`
- `PrepareTypeConfigurationData::prepareData()`: never called
- `etc/di.xml` preference for `Api\Data\CollectorUserInterface`: the interface does not exist

## Known inaccuracies

- `CollectorInterface` uses `CACHE_TAG` / `EVENT_PREFIX` `notification_dashboard_user`, and `CollectorUser` uses `notification_dashboard_notification`; observers on those model events fire for the wrong entities
- `Block/Adminhtml/Dashboard.php` declares a typed class constant (`protected const string`), which needs PHP 8.3, although a commit removed typed constants for PHP 8.2 projects
- `etc/db_schema_whitelist.json` lists foreign key names that differ from the `referenceId`s in `db_schema.xml`
- `etc/changelog.xml` stops at 1.0.12; later changes (e-mail subject prefix, grouped missing-images mail, `NotificationManagement`) are not listed

## Tests

- `Test/Integration/`: `TypeResolver`, `Schedule/Jobs`, `AddNotification`, all four collectors, e-mail channel, `FieldsetVisibility`; fixtures in `Test/Integration/_files/` and `Test/Fixture/Collector.php`
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-notification-dashboard/Test/` (run as in `mgs-cli`)
- Not covered: `Processor`, admin channel, controllers, `NotificationManagement`
