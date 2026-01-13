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

# Settings Variables

## Database

The database variable connects to a local or hosted database. 

```sql
$databases['default']['default'] = array (
  'database' => 'databaseName',
  'username' => 'userName',
  'password' => 'hardPassword',
  'prefix' => '',
  'host' => 'hostUrl',
  'port' => '3306',
  'isolation_level' => 'READ COMMITTED',
  'namespace' => 'Drupal\\mysql\\Driver\\Database\\mysql',
  'driver' => 'mysql',
  'autoload' => 'core/modules/mysql/src/Driver/Database/mysql/',
);
```

## Trusted-Host

The trusted host settings tell the website which hosts are authorized to access the site. This is an important security measure to ensure that fraudulent hosts cannot be used to access the site or create unauthorized clones.

This setting essentially tells the site which URL is allowed to access the site, and it affects both the production/live version of the site and the local development version. In the event that the host name changes, the trusted host settings must be modified to reflect this.

The trusted host setting looks like this:

```
$settings['trusted_host_patterns'] = [
  '^www\.its-cab\.test$',
  '^its-cab\.test$'
];
```

This is an array containing multiple comma-separated lines with the various host patterns. The standard is to indent each line with two spaces. The patterns themselves are defined using REGEX.

## Change the Database Connection

At the bottom of the settings.php file, you can find $databases['default']['default'] which is an array containing the database connection details. On a local environment, this will point at the local MySQL database. The staging environment will also have its own database, and the same is true for the production environment.

To change the database connection, change the below key-value pairs:

```
database: database name
username: database username
password: database password
host: either 'localhost' or the host provided by the server team
```

Learn more about [Changing the Database Connection in Drupal's Settings.php](https://ostraining.com/blog/drupal/change-the-database-connection/#:~:text=Change%20the%20Database%20Connection%20in%20Drupal%E2%80%99s%20Settings.php%201,...%206%20Step%20%236.%20Upload%20your%20changes%20).

## Reverse-proxy Settings

A Load Balancer may result in http protocol instead of https. This becomes more apparent when Drupal sites need to generate URLs like a metadata URL or ACS URL. If your site is generating these URLs with `http://` instead of `https://` then you need to add the below to your settings.php file:

```
$settings['reverse_proxy'] = TRUE;
$settings['reverse_proxy_addresses'] = array($_SERVER['REMOTE_ADDR']);
$settings['reverse_proxy_trusted_headers'] = \Symfony\Component\HttpFoundation\Request::HEADER_X_FORWARDED_PROTO | \Symfony\Component\HttpFoundation\Request::HEADER_FORWARDED;
```