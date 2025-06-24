The Drupal config is contained in a `settings.php` file located in `/project-folder/web/sites/default/`.

# Permissions

The settings.php file is read-only by default which is a security precaution to ensure the site is not able to alter it in any way. In order to make changes, you must locally change the permission of the file to give yourself write access, make the required changes, and once again harden the permissions. This ensures that the file contents are only changed in an authorized way and not by malicious actors. 

## Loosening Permissions

You can loosen permissions with the command:

```
chmod 777 settings.php
```

## Making Changes

You can make changes to `settings.php` using Vim/Vi or Nano. 

## Hardening Permissions

After making the required changes, it is highly recommended to harden the permissions to ensure website security. 

This is normally done with the command:

```
chmod 444 settings.php
```

However, due to the specific configuration of the web servers, the server team prefers the `settings.php` file to be set to permissions 775 using the command:

```
chmod 775 settings.php
```