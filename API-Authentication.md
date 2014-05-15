Thoughts from Jon Peck 2015-05-14

* HTTP Basic Auth over SSL
    * Easiest to work with for third-party developers
    * No need to keep track of sessions
* Username - Email address associated with account
* Password - API Key and/or Password associated with account
    * API Key advantage - keep track of use of particular API key, revoke if necessary
    * API Key disadvantage - rate limiting - should it be across all API keys or per-key?
    * Password advantage - easiest to implement
    * Password disadvantage - passwords are sacred and shouldn't be hard-coded
    * Both API key and Password - flexible, especially if someone just wants to kick the tires