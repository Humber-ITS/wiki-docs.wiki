# Apache

## Installation

Install Apache using homebrew: `brew install httpd`

Learn more about [Installing Apache using Homebrew](https://tecadmin.net/install-apache-macos-homebrew/).

## Configuration

The Apache configuration can be found in the directory `/opt/homebrew/etc/httpd/httpd.conf`.

The documentRoot is `/opt/homebrew/var/www`.

The default ports have been set in `/opt/homebrew/etc/httpd/httpd.conf` to `8080` and in `/opt/homebrew/etc/httpd/extra/httpd-ssl.conf` to `8443` so that httpd can run without sudo.

### Testing Apache Configuration

With manually edited configuration files like this, it is easy to make mistakes. You can run the below command to check the configuration syntax:

```
apachectl configtest
```

If all is well, it should output: `Syntax OK`

If there is some kind of a warning or error, it will instead output that error. An example of such an error is:

```
AH00557: httpd: apr_sockaddr_info_get() failed for (computer name)
```

There can be many different kinds of errors, so the best course of action is to copy the error and google it. To better be able to find the error, make sure you don't include some parts of the message that are unique to your setup, such as your computer name.

## Using Apache

The server can be started and stopped using the command line.

Start the Server: `brew services start httpd`

Stop the Server: `brew services stop httpd`

## Virtual Hosts

In order to use Apache to serve multiple sites, Virtual Hosts need to be enabled and configured.

### Enable Virtual Hosts

1. Open `/opt/homebrew/etc/httpd/httpd.conf` using Vim
2. Change the Listen port to 80: `Listen 80`
3. Enable Virtual Hosts by uncommenting the line: `#Include /opt/homebrew/etc/httpd/extra/httpd-vhosts.conf`
4. Load the mod_rewrite module by uncommenting the line: `#LoadModule rewrite_module lib/httpd/modules/mod_rewrite.so`

**Note:** any web frameworks use it to enable “pretty URLs”, letting site visitors use URLs like `/posts/2021/some-post-title/` while translating them into URLs like `/index.php?p=697` for the back-end.

1. Configure a server name to silence the warning that hostname cannot be determined: `ServerName www.example.com:8080` or `ServerName localhost:80`
2. Enable PHP by loading the PHP module: `LoadModule php_module /opt/homebrew/opt/php/lib/httpd/modules/libphp.so`
3. Add the below below the other include directives:

```
# PHP settings
Include /opt/homebrew/etc/httpd/extra/httpd-php.conf
```

1. Open `/opt/homebrew/etc/httpd/extra/httpd-php.conf` with Vim and add the below PHP configuration:

```
<IfModule php_module>
  <FilesMatch \.php$>
    SetHandler application/x-httpd-php
  </FilesMatch>

  <IfModule dir_module>
    DirectoryIndex index.html index.php
  </IfModule>
</IfModule>
```

Learn more about [Setting Up Virtual Hosts on macOS](https://www.git-tower.com/blog/apache-on-macos/).

### Configuring Virtual Hosts

Now that Virtual Hosts have been enabled, you can create new configurations in the `/opt/homebrew/etc/httpd/extra/httpd-vhosts.conf` file.

1. Open `/opt/homebrew/etc/httpd/extra/httpd-vhosts.conf` using Vim

2. Paste the below configuration for each website directory you want to host locally. Ensure you change the details as per the below explanation:

```
<VirtualHost *:80>
    ServerName its-site.test
    ServerAlias *.its-site.test
    DocumentRoot "/Users/ciesinsg/Documents/Repositories/its-site/web"

    <directory "/Users/ciesinsg/Documents/Repositories/its-site/web">
        Require all granted
        AllowOverride All
    </directory>
</VirtualHost>
```

**ServerName:** This is the root URL 

**ServerAlias:** This is similar to the root URL but with a wildcard for the prefix 

**DocumentRoot:** This is the web directory of the Drupal site 

**Directory:** This is the same web directory as Document root

**Note:** The `.test` domain can be used to differentiate the sites from real existing domains and avoid conflicts when visiting the local sites.

The other settings can be kept the same.

### Defining a New Host

After [Configuring Virtual Hosts](http://127.0.0.1:8000/developer-tools/#configuring-virtual-hosts), the final step required to be able to access the new site directory is to add the definition to the `/etc/hosts` file.

1. Due to the `/etc/hosts` file permissions, open the file using Vim as a superuser: `sudo vim /etc/hosts`.

2. Add a new definition to the file:

```
127.0.0.1       its.test
```