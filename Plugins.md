As of version 1.0.0, you can use third-party plugins for Terminus.

### Installation
Terminus defaults to looking for plugins in `~/terminus/plugins`. You can change the targeted plugin directory by setting the environment variable `TERMINUS_PLUGINS_DIR` to the directory of your choice.

### Directory Structure
A plugin should have a directory structure like this:
```
PluginName/
  Commands/
    CommandOne.php
    CommandTwo.php
  LICENSE.txt
  PluginName.php
  README.md
  composer.json
```
* The directory must be titled with the **PluginName**.
* Command classes must go into the **Commands** subdirectory to be located by Terminus.
* Include license information in **LICENSE.TXT**.
* The base class of your plugin should be named **PluginName.php**.
* Fill out the **README.md** so users will know how to use your plugin.
* Use Packagist dependencies and include your metadata with **composer.json**.

### Command Syntax
In order to make use of your commands, you must format the internal documentation in such a way as to permit the Dispatcher to read and make use of it.

#### Parent Classes
Terminus command classes all extend from either the TerminusCommand or CommandWithSSH classes. If you need to run a command on the Pantheon API via SSH, you should extend your class from CommandWithSSH. Otherwise, TerminusCommand will be the better option for you. CommandWithSSH is, itself, a child of TerminusCommand.

#### Command Name
The command name is indicated by the comment block directly above your class declaration. The word after the @comment tag will become the functional name of your command.
```
/**
 * A custom command
 *
 * @command special
 */
class SpecialCommand extends TerminusCommand {
```
To use this command, a user would enter `terminus special ...`.

#### Defining Subcommands
The syntax used here is identical to the syntax used within [WP-CLI](https://github.com/wp-cli/wp-cli).