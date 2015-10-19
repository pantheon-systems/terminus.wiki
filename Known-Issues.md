Non-functional `terminus wp` commands
-------------------------------------

Terminus executes `wp-cli` commands on the remote server, which is sandboxed for safety. It is therefore unable to access remote services (mysql, redis, solr) or your local filesystem. If you require the following commands, you will need to install wp-cli directly.

- `terminus wp import`
- `terminus wp db`

Non-functional `terminus drush` commands
----------------------------------------

Because Terminus executes `drush` commands on the remote server, it is unable to access your local file-system. If you require the following commands, you will need to install drush directly and use `terminus drush-aliases` to download connection info.

- `terminus drush sql-sync`
- `terminus drush sql-connect`