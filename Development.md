# Dev Mode

Dev mode is enabled by switching on some settings which make development quicker and easier. It is very important to only use these settings during development and disable them in production.

## Disable Caching

Disabling caching makes it possible to refresh the page and see CSS changes immediately. If this is not disabled, then you have to go to the admin menu and select Flush All Caches.

1. Go to **Admin -> Configuration -> Performance**
2. In the Caching section, select **<no caching>**

## Development Settings

Development settings contain options to enable Twig comments which output which templates are used to the page source. Additionally, you can disable Twig caching as well as several more development friendly options.

Go to **Admin -> Configuration -> Development -> Development Settings** and toggle on all of the below options:

<img width="769" alt="development-settings" src="https://github.com/user-attachments/assets/fdc8ab7e-48f1-47d5-bb59-3bc902134f52" />

## Disable Caching in Apache

In addition to the above settings, it is necessary to disable the caching of static assets such as CSS & JS within the server itself (Apache in our case).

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

## SCSS

While Drupal works with CSS, we decided to go with SCSS because of the benefits this provided. SCSS is class based and far easier to maintain than CSS, and it also provides additional useful features.

SCSS can be useful for nesting style code within classes so that duplicate code can be easily avoided. It also helps with readability and provides other useful functions.

### Folder Organization 

The easiest way to organize SCSS files within a theme is with the following folder structure:

```
.
└── theme-name/
    ├── css
    ├── fonts
    ├── images
    ├── js
    └── src/
        └── scss/
            ├── abstracts
            ├── base
            ├── components
            └── layout
```

### Abstracts

This folder houses files containing mutually accessible styles which can be imported into other files using `@use "../abstracts" as *;`. Examples of style you might want to reuse throughout the site are `_colors.scss`, `_variables.scss`, `_breakpoints.scss` and more.

To get this to work, it is necessary to create an `_index.scss` file in the `abstracts/` directory, and `@forward` each file you want to be able to `@use` in other files:

```
@forward './breakpoints';
@forward './colors';
@forward './variables';
```

### Base

Contains base styling for elements such as html, ul, headers, or any other style you want to apply to all elements across the site.

### Components

Contains style code for specific components on the site. For example, you may create a breadcrumb.scss file in the components folder to house all of the style for the breadcrumb component.

### Layout

Contains style code for specific pages or larger components which themselves contain components. An example for this might be navigation, forms, containers, or specific pages.

### Compiling SCSS

You can compile the SCSS files with any SCSS compiler. The easiest way is to use a custom script watch.sh which can be provided by George Ciesinski or found in the website root of the ITS or CAB websites. Once this script has been added to website root, it can be ran with: 

```
npm run watch
```

**Note:** This script creates a `watch.lock` file in website root to prevent a duplicate instance of the script from starting. You **must** close the script by going to the console and clicking **ENTER** which deletes this lock file. Closing the script improperly results in the .lock file failing to be deleted, so to start it again you must manually delete the `watch.lock` file and try running the watch file again.

# Drupal Docs

1. [Drupal API](https://api.drupal.org/api/drupal/10)
2. [Hooks](https://api.drupal.org/api/drupal/core%21core.api.php/group/hooks/10)