# Authentication

###Login
```terminus auth login```
#####Description
Log in as a user
#####Synopsis
```terminus auth login [<email>] [--password=<value>] [--session=<value>]
[--debug]```
#####Options
* &lt;email&gt;  
  Email address to log in as.
* --password=&lt;value&gt;  
  Log in non-interactively with this password. Useful for automation.
* _--session=&lt;value&gt;_  
  Authenticate using an existing session token
* _--debug_  
  Dump call information when logging in  

---

###Logout
```terminus auth logout```
#####Description  
Log yourself out and remove the secret session key.
#####Synopsis  
```terminus auth logout```  

---

###Whoami
```terminus bash whoami```
#####Description  
Find out what user you are logged in as.
#####Synopsis  
```terminus auth whoami```