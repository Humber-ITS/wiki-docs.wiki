# Dev Mode

Dev mode is enabled by switching on some settings which make development quicker and easier. It is very important to only use these settings during development and disable them in production.

## Disable Caching

Disabling caching makes it possible to refresh the page and see CSS changes immediately. If this is not disabled, then you have to go to the admin menu and select Flush All Caches.

1. Go to **Admin -> Configuration -> Performance**
2. In the Caching section, select **<no caching>**

## Development Settings

Development settings contain options to enable Twig comments which output which templates are used to the page source. Additionally, you can disable Twig caching as well as several more development friendly options.

Go to **Admin -> Configuration -> Development -> Development Settings** and toggle on all of the below options:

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
