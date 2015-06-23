## Terminus Command Comparison
Terminus CLI Command|Legacy Terminus Command|Description
--------------------|--------------------|--------------------
auth login |pantheon-auth|Authenticate against the Pantheon dashboard. Required before doing anything else.
auth logout |pantheon-logout|Clear any stored session data.
sites aliases|pantheon-aliases|Update the Pantheon Drush alias file at ~/.drush/pantheon.aliases.drushrc.php.
sites create |pantheon-site-create|Create a new site on Pantheon
sites delete |pantheon-site-delete|Delete a site from Pantheon.
sites hostnames add |pantheon-hostname-add|Add a hostname to a site you control.
sites hostnames remove |pantheon-hostname-remove|Remove a hostname from a site you control.
sites list |pantheon-sites|List your Pantheon sites.
organizations sites |pantheon-organization-sites|List the sites for an organization. Org admins only.
organizations list |pantheon-organizations|List your organization affiliations.
site info |pantheon-site-attributes|Get attributes for a particular site.
site backup list |pantheon-site-backups|List site backups (and exports).
site code branch-create |pantheon-site-branch-create|Create Git branch of master for a particular site.
site code branches |pantheon-site-branch-list|List Git branches for a particular site.
site owner |pantheon-site-change-owner|Change the owner of a site.
site clone-env |pantheon-site-clone|Clone content from one site environment to another.
site code commit |pantheon-site-commit|Commit changes in an on-server-dev environment.
site connection-mode |pantheon-site-connection-mode|Set or retrieve the connection mode of a specific site/environment.
site dashboard |pantheon-site-dashboard|Get the dashboard link for a site.
site deploy |pantheon-site-deploy|Deploy code to a particular environment.
site code diffstat |pantheon-site-diffstat|Get a list of changes (diffstat) to be commited in a remote on-server-dev environment.
site backup get --to-directory|pantheon-site-download-backup|Download a backup file from a specific site.
site create-env |pantheon-site-environment-create|Create a new multidev site environment.
site delete-env |pantheon-site-environment-delete|Delete a multidev site environment.
site environments |pantheon-site-environment-list|Get a list of site environments.
site redis clear |pantheon-site-environment-redis-clear|Clear redis cache of a site environment.
site backup get |pantheon-site-get-backup|Get a download link to a specific site backup.
site import OR sites create-from-import OR sites create --import |pantheon-site-import|Import an existing site to Pantheon
site backup load |pantheon-site-load-backup|Load db with a backup file from a specific site.
site backup create |pantheon-site-make-backup|Trigger an on-demand backup for a site/environment.
site mount |pantheon-site-mount|Mounts an environment file system to a local directory.
site notifications |pantheon-site-notifications|Get a list of notifications for a site to track ongoing jobs.
site service-level |pantheon-site-service-level|Update the service level for the site.
site team list |pantheon-site-team|Get the team for a site.
site team add-member |pantheon-site-team-add|Add someone to the team for a site.
site team remove-member |pantheon-site-team-remove|Remove someone from the team for a site.
site wake |pantheon-site-wake|Ensure a site environment is online and not suspended due to inactivity.
 |pantheon-pp|Direct pseudo-proxy interface. JSON only. For debugging.
 |pantheon-products|Get the list of available Drupal product start-states.
 |pantheon-site-branch-delete|Delete a Git branch from a particular site.
 |pantheon-site-name|Get the site name based on the UUID.
 |pantheon-site-tunnel|Opens a tunnel to a specific site/environment/service.
 |pantheon-site-tunnel-close|Closes the tunnel to a specific site/environment/service.
 |pantheon-site-tunnels|Get a list of open tunnels.
 |pantheon-site-uuid|Get the site UUID based on the name.
