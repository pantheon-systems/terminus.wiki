To get started with Terminus 2.0 you must first authenticate:

```
terminus auth login
Your email address?: josh@getpantheon.com
Your dashboard password (input will not be shown):
Logging in as josh@getpantheon.com
Success!
terminus sites show
+--------------------+-----------+---------------+--------------------------------------+
| Site               | Framework | Service Level | UUID                                 |
+--------------------+-----------+---------------+--------------------------------------+
| outlandish-josh    |           | personal      | 3ecd4d40-bdf2-4e52-a519-7e697ecdfe20 |
| multidev-sneakpeak |           | business      | 0706939a-fd1f-42fb-bd46-a5ce89ac5789 |
| sftp-mode-ftw      |           | free          | 100486f7-3488-eb11-10c4-9fbfab1996af |
| new-wp-spinup      | wordpress | free          | c33df3d3-deae-48ac-b4e1-97e36ea1ba34 |
+--------------------+-----------+---------------+--------------------------------------+
```

Currently the command-set exposed by the Pantheon CLI is limited:

[[Available Commands]]

[[Terminus Command Comparison]]

But you can keep track of the planned features here:

[[Planned Features]]

