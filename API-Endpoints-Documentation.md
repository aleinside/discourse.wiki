This document will always be a work-in-progress until there is a freeze of any sort on the routes.

See also:

 - Using API Keys to make requests
 - SSO protocol documentation: https://meta.discourse.org/t/official-single-sign-on-for-discourse/13045


## Miscellany
### /srv/status
**Parameters**: None  
**Response**:
 - Code 200, text `ok`: Forum is running
 - Code 500, text `shutting down`: The `/var/www/discourse/tmp/restart` file was touched, and the web process that served your request is about to restart itself.
 - Any other response: Forum is not running

### /error
**Parameters**: None  
**Response**: Code 500, no content.

### /site.json
**Parameters**: None  
**Response**: JSON.
TODO

### /about.json
**Parameters**: None  
**Response**: JSON data for the `/about` page.
