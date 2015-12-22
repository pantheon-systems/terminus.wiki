Non-functional `terminus wp`/`terminus drush` commands
-------------------------------------

Terminus executes remote commands, `wp-cli` and `drush`, on the remote server, which is sandboxed for security. Therefore, it is unable to access remote services (e.g. MySQL, Redis, Solr) or your local filesystem. If you require the following commands, you will need to install WP-CLI or Drush locally in order to run them.

#### WP-CLI

- `terminus wp 'import'`
- `terminus wp 'db'`

#### Drush

- `terminus drush 'sql-sync'`
- `terminus drush 'sql-connect'`