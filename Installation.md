## Basic Installation

Installing Terminus 2.0 is simple. Just run this in your favorite terminal client:

```curl https://github.com/pantheon-systems/cli/releases/download/0.5.5/terminus.phar -L -o /usr/local/bin/terminus && chmod +x /usr/local/bin/terminus```

In this command ```0.5.5``` corresponds to the version you are using. To roll-back to a previous version just change it to 0.4-beta.

## Curl Dependency

Terminus requires curl to be installed and available on the command-line.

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