# Art
```
terminus art <fist|unicorn|wordpress|druplicon>
```
# Authentication
```
terminus auth login [<email>] [--password=<value>] [--machine-token=<value>] [--debug]
terminus auth logout
terminus auth whoami
```
# CLI
```
terminus cli cache-clear [--cache=<cache>]
terminus cli cmd-dump
terminus cli completions --line=<line> [--point=<point>]
terminus cli console [--site=<site>]
terminus cli info [--format=<format>]
terminus cli param-dump
terminus cli session-clear
terminus cli session-dump
terminus cli version
```
# Instruments
```
terminus instruments list
```
# Machine Tokens
```
terminus machine-tokens delete [--machine-token-id=<id>] [--force]
terminus machine-tokens list
```
# Organizations
```
terminus organizations list
terminus organizations sites <add|remove|list> [--org=<id|name>] [--tag=<tag>] [--site=<site>]
terminus organizations team <list|add-member|remove-member|change-role> [--org=<id|name>] [--member=<email>] [--role=<role>]
```
# Single site
```
terminus site backups <get|load|create|list|get-schedule|set-schedule|cancel-schedule> [--site=<site>] [--env=<env>] [--element=<code|files|db|all>] [--to=<directory|file>] [--file=<filename>] [--latest] [--keep-for] [--day] [--username] [--password] [--database]
terminus site clear-cache [--site=<site>] [--env=<env>]
terminus site clone-content [--site=<site>] [--from-env] [--to-env] [--db-only] [--files-only]
terminus site code <log|branches|diffstat|commit> [--site=<site>] [--env=<env>] [--message=<message>]
terminus site connection-info [--site=<site>] [--env=<env>] [--field=<field>]
terminus site create-env [--site=<site>] [--to-env=<env>] [--from-env=<env>]
terminus site dashboard [--site=<site>] [--env=<env>] [--print]
terminus site delete [--site=<site>] [--force]
terminus site delete-branch [--site=<site>] [--branch=<branch>]
terminus site delete-env [--site=<site>] [--env=<env>] [--remove-branch]
terminus site deploy [--site=<site>] [--env=<test|live>] [--sync-content] [--cc] [--updatedb] [--note=<note>]
terminus site environment-info [--site=<site>] [--env=<env>] [--field=<field>]
terminus site environments [--site=<site>]
terminus site hostnames <list|add|remove|lookup|get-recommendations> [--site=<site>] [--env=<env>] [--hostname=<hostname>]
terminus site import-content [--site=<site>] [--url=<url>] [--element=<element>]
terminus site info [--site=<site>] [--field=<field>]
terminus site init-env [--site=<site>] [--env=<env>]
terminus site lock <info|add|remove> [--site=<site>] [--env=<env>] [--username=<username>] [--password=<password>]
terminus site merge-from-dev [--site=<site>] [--env=<env>]
terminus site merge-to-dev [--site=<site>] [--env=<env>]
terminus site mount [--site=<site>] --destination=<path> [--env=<env>]
terminus site new-relic [--site=<site>]
terminus site organizations <list|add|remove> [--site=<site>] [--org=<name|id>] [--role=<role>]
terminus site owner [--site=<site>]
terminus site redis <enable|disable|clear> [--site=<site>] [--env=<env>]
terminus site set-connection-mode [--site=<site>] [--env=<env>] [--mode=<value>]
terminus site set-https-certificate [--site=<site>] [--env=<env>] [--certificate=<value>] [--private_key=<value>] [--intermediate_certificate=<value>]
terminus site set-instrument [--site=<site>] [--instrument=<UUID>]
terminus site set-owner [--site=<site>] [--member=<email>]
terminus site set-php-version [--site=<site>] [--env=<env>] [--version=<php-version>]
terminus site set-service-level [--site=<site>] [--level=<value>]
terminus site solr <enable|disable> [--site=<site>]
terminus site tags <add|remove|list> [--site=<site>] [--org=<name|id>] [--tag=<tag>]
terminus site team <list|add-member|remove-member|change-role> [--site=<site>] [--member=<email>] [--role=<role>]
terminus site upstream-info [--site=<site>]
terminus site upstream-updates [<list|apply>] [--site=<site>] [--env=<name>] [--accept-upstream] [--updatedb]
terminus site wake [--site=<site>] [--env=<env>]
terminus site wipe [--site=<site>] [--env=<env>]
```
# Sites
``` 
terminus sites aliases [--print] [--location=<location>]
terminus sites create [--site=<site>] [--name=<name>] [--label=<label>] [--upstream=<upstreamid>] [--org=<id>]
terminus sites import [--url=<url>] [--name=<name>] [--site=<site>] [--label=<label>] [--org=<id>]
terminus sites list [--team] [--org=<id>] [--name=<regex>] [--cached]
terminus sites mass-update [--report] [--upstream=<upstream>] [--no-updatedb] [--xoption=<theirs|ours>] [--tag=<tag>] [--org=<id>] [--cached]
```
# Upstreams
```
terminus upstreams list [--category=<category>] [--type=<type>] [--framework=<drupal|wordpress>]
```
# Workflows
```
terminus workflows list [--site=<site>]
terminus workflows show [--workflow_id] [--site=<site>] [--latest-with-logs]
terminus workflows watch [--site=<site>]
```
# Drush
```
terminus drush "<Drush command> <Drush args>" [--site=<site>] [--env=<env>]
```
# WP
```
terminus wp "<WP-CLI command> <WP-CLI args>" [--site=<site>] [--env=<env>]
```
# Global Parameters
```
 --colorize
 Use color in output
 --debug
 Get debug output
 --yes
 Answer yes to all prompts
 --format=<json|bash|silent>
 Change the output type to JSON, bash, or silent
```

See `terminus help <command> <subcommand>` for more information on a specific subcommand.