# Authentication
```
usage: terminus auth login [<email>] [--password=<value>] [--debug]
   or: terminus auth logout
   or: terminus auth whoami

See 'terminus help auth <command>' for more information on a specific command.
```
# CLI
```
usage: terminus cli cache-clear
   or: terminus cli cmd-dump
   or: terminus cli completions
   or: terminus cli info
   or: terminus cli param-dump
   or: terminus cli session-clear
   or: terminus cli session-dump
   or: terminus cli version

```
# Sites
``` 
usage: terminus sites aliases [--print] [--location=<location>]
   or: terminus sites create [--product=<productid>] [--name=<name>] [--label=<label>] [--org=<org>] [--import=<url>]
   or: terminus sites create-from-import
   or: terminus sites delete --site=<site> [--all] [--force]
   or: terminus sites list

See 'terminus help sites <command>' for more information on a specific command.
```

# Single site
```
usage: terminus site attributes [--site=<site>] [--env=<env>]
   or: terminus site backups <get|load|create|list> [--site=<site>] [--env=<env>] [--element=<code|files|db|all>] [--to=<directory>] [--latest]
   or: terminus site branch-create [--site=<site>] --branch=<branch>
   or: terminus site clear-cache [--site=<site>] [--env=<env>]
   or: terminus site clone-env [--site=<site>] [--from-env] [--to-env] [--db] [--files]
   or: terminus site code <log|branches|branch-create|diffstat|commit> [--site=<site>] [--env=<env>] [--message=<message>] [--branchname=<branchname>]
   or: terminus site create-env [--site=<site>] [--env=<env>] [--from-env=<env>]
   or: terminus site dashboard [--site=<site>]
   or: terminus site delete-env [--site=<site>] [--env=<env>]
   or: terminus site deploy [--site=<site>] [--env=<env>] [--from=<env>] [--cc] [--updatedb] [--note=<note>]
   or: terminus site environments [--site=<site>]
   or: terminus site hostnames <list|add|remove> [--site=<site>] --env=<env> [--hostname=<hostname>]
   or: terminus site import [--site=<site>] --url=<url>
   or: terminus site info [--site=<site>] [--field=<field>]
   or: terminus site instrument [--site=<site>] [--change-to-org=<org>]
   or: terminus site jobs [--site=<site>]
   or: terminus site lock <info|add|remove> [--site=<site>] [--env=<env>] [--username=<username>] [--password=<password>]
   or: terminus site mount [--site=<site>] --destination=<path> [--env=<env>]
   or: terminus site new-relic [--site=<site>]
   or: terminus site notifications [--site=<site>]
   or: terminus site organizations <list|add|remove> [--site=<site>] [--org=<org>] [--role=<role>]
   or: terminus site owner [--site=<site>] [--set=<value>]
   or: terminus site redis <clear> [--site=<site>] [--env=<env>]
   or: terminus site service-level [--site=<site>] [--set=<value>]
   or: terminus site set-connection-mode [--site=<site>] [--env=<env>] [--mode=<value>]
   or: terminus site team <list|add-member|remove-member> [--site=<site>] [--member=<email>]
   or: terminus site upstream-info [--site=<site>]
   or: terminus site upstream-updates [<list|apply>] [--site=<site>] [--env=<env>] [--accept-upstream]
   or: terminus site wake [--site=<site>] [--env=<env>]
   or: terminus site wipe [--site=<site>] [--env=<env>]

See 'terminus help site <command>' for more information on a specific command.
```

# Organizations
```
usage: terminus organizations list
   or: terminus organizations sites [--org=<org>] [--add=<site>] [--remove=<site>]

See 'terminus help organizations <command>' for more information on a specific command.
```

# Drush
```
usage: terminus drush <commands> [--<flag>=<value>] --site=<site> [--env=<environment>]

<commands>...
    The Drush commands you intend to run.

[--<flag>=<value>]
    Additional Drush flag(s) to pass in to the command.

--site=<site>
    The name (DNS shortname) of your site on Pantheon.

[--env=<environment>]
    Your Pantheon environment. Default: dev
```
# WP
```
usage: terminus wp <commands> [--<flag>=<value>] --site=<site> [--env=<environment>]

<commands>...
    The WP-CLI commands you intend to run.

[--<flag>=<value>]
    Additional WP-CLI flag(s) to pass in to the command.

--site=<site>
    The name (DNS shortname) of your site on Pantheon.

[--env=<environment>]
    Your Pantheon environment. Default: dev
```
# Global Parameters
```
  --interactive
      Gather input interactively

  --verbose
      Show verbose output

  --colorize
      Use color in output

  --silent
      Suppress output

  --json
      Force json output

  --nocache
      Bypass cache

  --debug
      Get debug output

  --bash
      Bash-friendly output

  --yes
      Answer yes to all prompts
```