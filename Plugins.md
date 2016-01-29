As of version 1.0.0, you can use third-party plugins for Terminus.

## Installation
Terminus defaults to looking for plugins in `~/terminus/plugins`. To install a plugin, download it, extract it, and place the extracted directory in `~/terminus/plugins`. You may need to create this directory if it doesn't exist.

You can change the targeted plugin directory by setting the environment variable `TERMINUS_PLUGINS_DIR` to the directory of your choice.

## Writing Plugins
### Directory Structure
A plugin should have a directory structure like this:
```
PluginName/
  Commands/
    CommandOne.php
    CommandTwo.php
  LICENSE
  PluginName.php
  README.md
  composer.json
```
* Command classes must go into the **Commands** subdirectory to be located by Terminus.
* Include license information in **LICENSE**.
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
The syntax used here is identical to the syntax used within [WP-CLI](https://github.com/wp-cli/wp-cli). Any argument/flag/action/etc which is in block quotes (`[`, `]`) is not required. If a component not in block quotes is not included, Terminus will err.

```
/**
 * A command illustrating how a command is constructed
 *
 * ## OPTIONS
 *
 * <required>...
 * : One or more words after the subcommand name, required
 *
 * [<optional>]
 * : A single word, optional
 *
 * <pick|one|of|these>
 * : A single word which must be one of the words in the list
 *
 * [--flag]
 * : Filter sites you are a team member of
 *
 * [--arg=<value>]
 * : An optional argument
 *
 * --argument=<with|specific|values>
 * : Force a user to choose one of a specific set of values
 *
 * @subcommand subcommand
 * @alias another-name
 */
public function subcommand($args, $assoc_args) {
```

* ` * A command illustrating how a command is constructed`

  The line at the top will appear as your description in the help section for your command.
* ` * <required>...`

This captures everything after the subcommand name which does not use double dashes (`--`). It is mutually exclusive with other `<word>...`, `<word|word>`, and `<word>` options and is only displayed with others here for explanation. All words meeting these criteria will be put into the `$args` parameter of the subcommand function.
>   `terminus command subcommand Come`

>   will run `Command->subcommand(['Come'], [])`,

>   `terminus command subcommand my friends tis`

>   will run `Command->subcommand(['my', 'friends', 'tis'], [])`,

>   `terminus command subcommand "not to late to seek"`

>   will run `Command->subcommand(['not too late to seek'], [])`

* ` * [<optional>]`

This captures a single word in the same way as the previous example does, but only one. It is mutually exclusive with other `<word>...` and `<word>` options and is only displayed here for explanation.
>   `terminus command subcommand a`

>   will run `Command->subcommand(['a'], [])`,

>   `terminus command subcommand newer world to`

>   will err

>   `terminus command subcommand "sail beyond the sunset"`

>   will run `Command->subcommand(['sail beyond the sunset'], [])`

* ` * <pick|one|of|these>`

This captures a single word in the same way as the previous example does, but only one of the listed ones. It is mutually exclusive with other `<word>...`, `<word|word>`, and `<word>` options and is only displayed with others here for explanation.
>   `terminus command subcommand pick`

>   will run `Command->subcommand(['pick'], [])`,

>   `terminus command subcommand one of`

>   will err,

>   `terminus command subcommand "these"`

>   will run `Command->subcommand(['these'], [])`

* ` * [--flag]`

If present, this will be captured as an `$assoc_args` array member with the key `flag` and a value of `true`.
>   `terminus command subcommand --flag`.

>   will run `Command->subcommand([], ['flag' => true])`,

>   `terminus command subcommand --flag=there`

>   will err

* ` * [--arg=<value>]`

If present, this will be captured as an `$assoc_args` array member with the key `arg` and a value of whatever comes after the equals sign.
>   `terminus command subcommand --arg=and`

>   will run `Command->subcommand([], ['arg' => 'and'])`,

>   `terminus command subcommand --arg=the baths of`
>   will err
>   `terminus command subcommand --arg="all the western stars"`

>   will run `Command->subcommand([], ['arg' => 'all the western stars'])`

* ` * --argument=<with|specific|values>`

If present, this will be captured as an `$assoc_args` array member with the key `arg` and only one of the listed values. If the value is not one of those listed, Terminus will err.
>   `terminus command subcommand --argument=with`

>   will run `Command->subcommand([], ['argument' => 'with'])`,

>   `terminus command subcommand --argument="until I die"`

>   will err,

>   `terminus command subcommand --argument`

>   will err

* ` * : Text here`

>The text underneath any of your components will be the help text explaining to users how to use that argument/flag/etc.

For an example plugin see: https://github.com/pantheon-systems/cli-plugin-example