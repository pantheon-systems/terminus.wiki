# Sites
``` 
usage: terminus sites create
   or: terminus sites delete
   or: terminus sites show [--nocache] [--bash] [--json]
```

# Single site
```
usage: terminus site backup-make --env=<env> --site=<site> [--code] [--files] [--db]
   or: terminus site backups --site=<site> [--env=<env>] [--nocache] [--latest]
   or: terminus site branch-create --site=<site> --branch=<branch>
   or: terminus site clear-caches --site=<site> [--env=<env>]
   or: terminus site clone-env --site=<site> [--from-env] [--to-env] [--db] [--files]
   or: terminus site create-env --site=<site> --env=<env>
   or: terminus site deploy --site=<site> [--env=<env>] [--cc] [--update]
   or: terminus site diffstat --site=<site> --env=<env> [--filter] [--nocache] [--bash]
   or: terminus site environments --site=<site>
   or: terminus site get-backup --site=<site> [--env=<env>] [--element=<code|files|db>] [--to-directory=<directory>]
   or: terminus site import --site=<site> --url=<url>
   or: terminus site info --site=<site> [--nocache] [--bash]
   or: terminus site jobs --site=<site>
   or: terminus site load-backup --site=<site> [--env=<env>] [--element=<code|files|db>] [--to-directory=<directory>]
   or: terminus site mount --site=<site> --destination=<path> [--env=<env>]
   or: terminus site upstream-info --site=<site>
   or: terminus site upstream-updates --site=<site> [--apply-to=<env>]
   or: terminus site wipe --site=<site> [--env=<env>]
```