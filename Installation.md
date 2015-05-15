## Basic Installation

Installing Terminus 2.0 is simple. Just run this in your favorite terminal client:

```curl https://github.com/pantheon-systems/cli/releases/download/0.5.5/terminus.phar -L -o /usr/local/bin/terminus && chmod +x /usr/local/bin/terminus```

In this command ```0.5.5``` corresponds to the version you are using. To roll-back to a previous version just change it to 0.4-beta.

**To get started with Terminus 2.0 you must first authenticate:**

```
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

At the very least you need these packages installed:

```
php5-cli
php5-curl
```

## Bleeding edge installation 

If you want to contribute to the project the best way to install is to fork the branch and then git clone your fork. You will also need composer installed in your dev environment ([install composer](https://getcomposer.org/doc/00-intro.md)). For instance: 

```git clone git@github.com:pantheon-systems/cli.git ~/cli && cd ~/cli && composer update && scripts/build.sh```

You will now have a file in ```builds/terminus```. You can copy that to your usr bin:

```cp builds/terminus /usr/local/bin/terminus```

For active development, you may want to symlink to your most current build:

```ln -s $PWD/builds/terminus /usr/local/bin/terminus```

## Developing
Since a .phar file is a binary representation of the project, changes you make to the code will not be used unless you rebuild with the process above. 

Alternatively you can invoke and test php code directly by running: 
```bin/terminus command subcommand args```

This will save you having to rebuild the phar file on every small change

## Composer

Terminus this available from [Packagist](https://packagist.org/packages/terminus/terminus). Add is to your project with ```composer require terminus/terminus '*'```