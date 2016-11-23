The latest versions of Terminus (0.10.3) contain support for third-party plugins for Terminus. This support is being refined for inclusion in version 1.0.

# Installation
Terminus defaults to looking for plugins in `~/terminus/plugins`. To install a plugin, download it, extract it, and place the extracted directory in `~/terminus/plugins`. You will need to create this directory if it doesn't exist.

```bash
# Install the example plugin to assist with developing your own:
mkdir -p ~/terminus/plugins
cd ~/terminus/plugins
git clone https://github.com/pantheon-systems/terminus-plugin-example
terminus hello
[2016-03-31 23:56:16] [info] Hello, World!
```
You can also change the targeted plugin directory by setting the environment variable `TERMINUS_PLUGINS_DIR` to the directory of your choice.

# List of Plugins

* [Terminus Plugin Example](https://github.com/pantheon-systems/terminus-plugin-example) - A simple plugin for Terminus-CLI to demonstrate how to add new commands
* [All Aliases Plugin](https://github.com/pantheon-systems/all-aliases-plugin) - A plugin for Terminus which creates a complete Drush aliases file.
* [Secrets](https://github.com/pantheon-systems/terminus-secrets-plugin) - help managing a private secrets.json file securely in your environments.
* [Quicksilver](https://github.com/pantheon-systems/terminus-quicksilver-plugin) - helpers for working with the Quicksilver examples.
* [Terminus-Composer](https://github.com/rvtraveller/terminus-composer) - Terminus Plugin to run Composer commands on Pantheon sites.
* [Filer](https://github.com/sean-e-dietrich/terminus-filer) - assists with opening Pantheon sites in many popular SFTP GUI clients.
* [Pancakes](https://github.com/derimagia/terminus-pancakes) - open any Pantheon site database using a SQL GUI client.
* [Backup All](https://github.com/uberhacker/backup-all) - backup all your sites with one command!
* [Terminus Plugin Manager](https://github.com/uberhacker/tpm) - manage all your Terminus plugins.
* [Terminus Plugin Search](https://github.com/uberhacker/tps) - search for Terminus plugins.
* [Terminus Plugin Help](https://github.com/uberhacker/tph) - get advanced help for plugins.
* [Terminus Sites Status](https://github.com/uberhacker/tss) - reports the status of all available sites.
* [Mass Contrib Update](https://github.com/uberhacker/mcu) - perform Drupal contrib module or theme updates.
* [Mass WordPress Update](https://github.com/DinkumInteractive/mwu) - perform WordPress plugin or theme updates.
* [Sillyart](https://github.com/pi-ron/silly-art) - view Silly ASCII artwork.
* [Lockr](https://github.com/lockr/lockr-terminus) - help manage items in [Lockr](http://lockr.io/) and the Drupal key module.
* [Omniscient](https://github.com/rvtraveller/terminus-omniscient) - Enable New Relic Pro (for free) on all Pantheon sites you have access to.
* [SiteClone](https://github.com/ucb-ist-drupal/SiteClone) - Terminus plugin for cloning a site.

Developers are invited to announce new plugins via the [Power Users](https://pantheon.io/docs/power-users/) mailing list. 

# Writing Plugins
## Directory Structure
A plugin should have a directory structure like this:
```
PluginName/
  Commands/
    CommandOne.php
    CommandTwo.php
  LICENSE
  README.md
  composer.json
```
* Command classes must go into the **Commands** subdirectory to be located by Terminus.
* Include license information in **LICENSE**.
* Fill out the **README.md** so users will know how to use your plugin.
* Use Packagist dependencies and include your metadata with **composer.json**.

## Command Syntax
In order to make use of your commands, you must format the internal documentation in such a way as to permit the Dispatcher to read and make use of it.

#### Command Name / Class Definition
The command name is indicated by the comment block directly above your class declaration. The word after the @command tag will become the functional name of your command.

```
/**
 * Actions to be taken on an individual site [1]
 *
 * @command site [2]
 */
class SiteCommand extends TerminusCommand { [3]
```
To use this command, a user would enter `terminus site ...` followed by the subcommand and arguments.

1. This is the description of the command. It will appear when you use `terminus help site`.

2. You must name your command using the `@command` tag. This is how you will access your command. You can give your command the same name as another (even core) command to add subcommands to it.

3. We recommend that your command extend from one of our two base command classes, `Terminus\Commands\TerminusCommand` or its descendant, `Terminus\Commands\CommandWithSSH`.

#### Defining Subcommands
The syntax used here is identical to the syntax used within [WP-CLI](https://github.com/wp-cli/wp-cli). Any argument/flag/action/etc which is in block quotes (`[`, `]`) is not required. If a component not in block quotes is not included upon running the command, Terminus will err.

Any argument preceded by double dashes (`--`) will be passed into the command function in the `$assoc_args` indexed array, the second parameter of the function. Arguments without will be put into the unindexed `$args` array, the first parameter of the function. Any argument which is
```
/**
 * Code-related commands [1]
 *
 * <log|branches|diffstat|commit> [2]
 * : Options are log, branches, diffstat, and commit
 *
 * [--site=<site>] [3]
 * : Name of the site
 *
 * [--env=<env>]
 * : Site environment
 *
 * [--message=<message>]
 * : Message to use when committing on-server changes
 */
public function code($args, $assoc_args) { [4]
```
1. This is the **description of your subcommand**. It will appear when you use `terminus help site code`.

2. The dispatcher will decide that the first word after `terminus site code` without a preceding double dash (`--`) is the **unnamed argument** mentioned here. The pipes separate all the acceptable options and any other will cause an error. The unnamed argument is delineated by a space or offset by quotes. (e.g. `"this is one arg"` or `thisisonearg`)

3. A **named argument** must be preceded by a double dash, the name of the argument, and string, delineated by a space or offset by quotes. (e.g. `--site="this is one arg"` or `--site=thisisonearg`)

4. If no tag is present to name the command, it will be given the **name** of its function. Here, it is `code`.

```
/**
 * Show all sites user has access to
 *
 * [--team] [1]
 * : Filter for sites you are a team member of
 *
 * [--org=<id>]
 * : Filter sites you can access via organization
 *
 * [--name=<regex>]
 * : Filter sites you can access by name
 *
 * [--cached]
 * : Causes the command to return a cached sites list instead of retrieving anew
 *
 * @subcommand list [2]
 * @alias show [3]
 */
public function index($args, $assoc_args) {
```
1. A **flag** is a type of named argument which, if present in a command, will be set to `true`. (e.g. `--team` will add `$assoc_args['team'] = true;`)

2. You can **name** your subcommand something other than its function name by using the `@subcommand` tag. If you include this, the name of the function will no longer work to access the function by.

3. **Alias** the subcommand with an alternate name with the `@alias` tag. If you use this, both the indicated subcommand name and the alias will work to access the function by.

```
/**
 * Invoke Drush commands on a Pantheon development site
 *
 * <commands>... [1]
 * : The Drush command you intend to run with its arguments, in quotes
 *
 * [--site=<site>]
 * : The name of your site on Pantheon
 *
 * [--env=<environment>]
 * : Your Pantheon environment. (Default is dev)
 */
public function __invoke($args, $assoc_args) { [2]
```
This is a different type of command from those in previous examples. The example used here is the `terminus drush` command, which is a descendant of CommandWithSSH. With an `__invoke` function, the command does not take subcommands, but 

1. The dispatcher will decide that all words after `terminus drush` without preceding double dashes (`--`) are the **multiple unnamed arguments** mentioned here. Multiple words will be accepted here and all will be fed into `$args`. (e.g. `terminus drush hello world` will run `DrushCommand#__invoke(['hello', 'world'], [])`)

2. The `__invoke` function has `$args` and `$assoc_args` parameters like subcommands do. They are used in the same manner as with any subcommand.

## Input Helper
Terminus comes with an Input helper to aid you in gathering information the user has provided or has yet to provide. Each descendant of `TerminusCommand` inherits a function called `input()` which returns a constructor-instantiated property which contains an instance of `Input`. The documentation for each input funciton can be found [in the documentation automatically generated for Terminus](https://github.com/pantheon-systems/terminus/blob/master/docs/Helpers/InputHelper.md).

## Outputting
Each descendant of `TerminusCommand` inherits a function called `output()` which returns the injected `Outputter` object, set with the formatter selected by either settings or a given command. The documentation for each outputter function can be found [in the documentation automatically generated for Terminus](https://github.com/pantheon-systems/terminus/blob/master/docs/Outputters/Outputter.md).

The outputter logs to STDOUT. As a rule, we only send to the outputter any result which is explicitly asked for from the command. For example, `terminus sites list` would send the list of sites to the outputter, but `terminus site deploy` would send nothing to the outputter since it's a command to act rather than one to reply. Any information not explicitly asked for should be sent to the logger.

## Logging
Each descendant of `TerminusCommand` inherits a function called `log()` which returns the injected `Logger` object, set to format the data it is given by either settings or a given command. The logger complies with [PSR-3](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md).
