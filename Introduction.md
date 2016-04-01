Terminus is a tool for interacting with your account on the [Pantheon](https://pantheon.io) platform. It permits you to conduct site-management operations in a scriptable manner.

## System Requirements

- PHP 5.5.9+
- [PHP-CLI](http://www.php-cli.com/)
- [PHP-CURL](http://php.net/manual/en/curl.setup.php)

## Installation
> You can install Terminus just about anywhere on your system. In this section, we'll use `/install/location` to stand in for your chosen installation location.

####Installing with Composer

The fastest and easiest way to install Terminus is via Composer. Simply run this in your terminal client:
```
composer require pantheon-systems/terminus
```

You can optionally install Terminus globally like so:
```
composer global require pantheon-systems/terminus
```
This effectively makes your `/install/dir` = `~/.composer/vendor/pantheon-systems/terminus`.

####Installing with cURL

Run this in this in your terminal client:
```bash
curl https://github.com/pantheon-systems/terminus/releases/download/<target version number>/terminus.phar -L -o /usr/local/bin/terminus && chmod +x /usr/local/bin/terminus
```

####Installing with Git
To install with Git and use Terminus HEAD, you should clone this repository and run Terminus directly. If you would like to contribute to the Terminus source, this is the way you should install it. You will require Composer for this installation.

1. Clone the repository. If you plan on contributing to the project, create a fork and clone the fork instead.
  ```bash
  cd /install/location
  git clone https://github.com/pantheon-systems/terminus.git terminus
  ```
Or replace /install/location with the directory to which you would like to install.

2. Install the Composer dependencies.
  ```bash
  cd terminus
  composer install
  ```
You can now run the bleeding-edge version of Terminus via:
  ```bash
  bin/terminus
  ```

**Optionally**, for ease of development, we suggest aliasing or setting the path to this script in your Bash configuration file. This file is located at ~/.bashrc on Linux and ~/.bash_profile on Mac.
```bash
alias terminus="/install/location/terminus/bin/terminus"
```
or
```bash
export PATH="$PATH:/install/location/terminus/bin"
```
Once you source the file or restart your terminal client, you can now make use of Terminus using
```bash
terminus
```