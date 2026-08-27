# Bluecadet Redirect Importer

Adds an admin form to bulk import Drupal redirects from an uploaded CSV file.

## CSV Format

Upload a CSV file with 2 header rows and 4 columns: **From**, **To**, **Redirect Status**, **Language**.

Items with the same From/Language will be overwritten.

You can use the [Template Spreadsheet](https://docs.google.com/spreadsheets/d/15bIUcZd4PZeCC_htpSZGNXPsPyL3NUvsMegO9jJJKYU) to get started.

## Requirements

- Drupal 9 or Drupal 10
- PHP 7.4 or PHP 8.0 or higher
- Requires the [Redirect](https://www.drupal.org/project/redirect) module

## Versions

### 1.x Branch — completely outdated, do not use.

< Drupal 8.9 compatible.

### 2.x Branch

Drupal 8.9 and Drupal 9 compatible.

### 3.x Branch

Drupal 9 & 10 compatible. PHP 8 compatible.

## Includes

- An admin form at `/admin/config/search/redirect/bulk-import` (under Redirect settings) for uploading a CSV file to bulk-create redirects, gated by the `bc import redirects` permission.

**Not yet implemented:** the actual CSV-parsing (`buildDataFromFile()`) and batch-invocation (`batch_set($batch)`) code in `src/Form/RedirectImporter.php` is commented out. As of the current 3.1 branch, submitting the form uploads and saves the file but does not import any redirects — the batch is built but never set.

## Not using Composer

If you are not using composer, you can delete all unneeded files.

- composer.json

## Using Composer

If you are using composer to manage Drupal modules, make sure you add custom
location for this module to be downloaded to. You must add the installer types
line as well as the location for the module.

```json
  ...
  "installer-types": ["custom-drupal-module"],
  "installer-paths": {
    "web/core": ["type:drupal-core"],
    "web/modules/contrib/{$name}": ["type:drupal-module"],
    "web/modules/custom/{$name}": ["type:custom-drupal-module"],
    "web/profiles/contrib/{$name}": ["type:drupal-profile"],
    "web/themes/contrib/{$name}": ["type:drupal-theme"],
    "drush/contrib/{$name}": ["type:drupal-drush"]
  },
  ...
```

## Changelog

### 8.x-2.1.0

- Updated dependencies so we can use Composer v2

<br>
<br>
<br>

## Proudly developed @ Bluecadet

<p style="background-color: white; padding: 20px">
  <a href="https://www.bluecadet.com/"><img style="max-width: 50%; min-width: 300px; background: white; padding: 20px;" src="https://www.bluecadet.com/wp-content/themes/bluecadet-2018/images/logo/logo-bluecadet-black.svg" alt="Bluecadet"></a>
</p>
