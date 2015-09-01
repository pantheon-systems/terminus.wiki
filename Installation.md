## Basic Installation

Installing Terminus is simple. Just run this in your favorite terminal client:

```bash
$ curl https://github.com/pantheon-systems/cli/releases/download/0.7.1/terminus.phar -L -o /usr/local/bin/terminus && chmod +x /usr/local/bin/terminus
```

In this command `0.7.1` corresponds to the version you are using. To roll-back to a previous version just change it to the corresponding release number.

**To get started with Terminus 2.0 you must first authenticate:**

```bash
terminus auth login
Your email address?: josh@getpantheon.com
Your dashboard password (input will not be shown):
Logging in as josh@getpantheon.com
Success!
terminus sites show
+--------------------+-----------+---------------+--------------------------------------+
| Site               | Framework | Service Level | UUID                                 |
+--------------------+-----------+---------------+--------------------------------------+
| outlandish-josh    |           | personal      | 3ecd4d40-bdf2-4e52-a519-7e697ecdfe20 |
| multidev-sneakpeak |           | business      | 0706939a-fd1f-42fb-bd46-a5ce89ac5789 |
| sftp-mode-ftw      |           | free          | 100486f7-3488-eb11-10c4-9fbfab1996af |
| new-wp-spinup      | wordpress | free          | c33df3d3-deae-48ac-b4e1-97e36ea1ba34 |
+--------------------+-----------+---------------+--------------------------------------+
```

More [usage information](https://github.com/pantheon-systems/cli/wiki/Usage)

## Dependencies

Terminus requires php and curl to be installed and available on the command-line.

### Mac OSX / Linux:
At the very least you need these packages installed:

- `php5-cli`
- `php5-curl`
- [Composer](https://getcomposer.org/download/)

### Windows:

[Install Cygwin](https://pantheon.io/docs/articles/local/installing-cygwin-on-windows/) with the following packages:
- `curl` and `openssh` from Net category 
- `php`, `php-curl`, `php-jsonc`, and `php-phar` from PHP category

## Bleeding Edge & Development 

To use Terminus HEAD, you should clone this repository and run terminus directly. Be sure you have the dependencies above installed.

```bash
# Clone the repository; or fork and clone if you plan on contributing code
cd $HOME (replace $HOME with the directory where you would like to install)
git clone https://github.com/pantheon-systems/cli.git pantheon-cli

# Install the composer dependencies
cd pantheon-cli
composer install

# Run terminus directly (from the directory you cloned the repo)
bin/terminus

## OPTIONAL ## 

# For ease of development, alias it or set the path
# in your ~/.bashrc (Linux) or ~/.bash_profile (MAC)
alias terminus="$HOME/pantheon-cli/bin/terminus"
or
export PATH="$PATH:$HOME/pantheon-cli/bin"
# Linux
source ~/.bashrc
# MAC
source ~/.bash_profile

# then invoke it
terminus
```