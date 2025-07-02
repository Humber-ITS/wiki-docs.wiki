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



