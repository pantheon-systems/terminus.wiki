Thoughts from Jon Peck 2015-05-14

* Functions to get atomic pieces of information about a site instead of having to generate it
    * Examples: VCS URL, rsync path, redis credentials
* Less monolithic site information
    * Currently, it's super heavy and contains a lot of internal information that isn't typically helpful
* GET sites should be minimal, GET sites/[site] should carry more detail
* Site information should include site label (I don't think that's exposed)
* Clearer lists of jobs & notifications
    * Provide unique identifiers
    * Check status of a particular job / notification by unique ID
    * Filter notifications / jobs by type