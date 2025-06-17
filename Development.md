# Theming 

Drupal relies on contributed and custom themes to tell it how to display page content. The Humber ITS and CAB sites use a custom theme built in house instead of public contributed themes.

## Generating a New Theme using Starterkit

You can use PHP to generate a new theme from the website root folder:

```php
php core/scripts/drupal generate-theme theme-name
```

This generates a new theme in the `/themes` directory which can then be installed normally.

## Using the Custom Theme in a Drupal Site

The custom theme should be placed into the `project-folder/web/themes` directory.
