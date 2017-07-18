## Setting Up PopHealth For API Access
From popHealth configuration file (located in popHealth/config/popHealth.yml), set the “enable_csrf_for_apis” parameter to false

``enable_csrf_for_apis: false``

Save the file and restart apache server and pophealth_delayed_worker process.
The following examples use [Postman](https://www.getpostman.com/) application to access the popHealth REST interface.

## How to Pass the Credentials to the API?
popHealth uses “Basic Auth”.  Every service call requires user/password for authentication.  Example: Retrieve a list of popHealth users - [GET /api/admin/users](http://pophealth-demo.osehra.org/apipie/5.0/Admin::Users/index.html).  Note the setting for “Basic Auth” and the returned JSON data.
![API Authentication](https://osehra.org/sites/default/files/Authentication.png)
## How to import a single patient file (Cat I or C-CDA) to a practice
Use [POST /api/patients](http://pophealth-demo.osehra.org/apipie/5.0/patients/create.html).  Note that the setting for Authorization doesn’t change.   The example below shows the “Body” setup for the Post call.
![Load Patient File](https://osehra.org/sites/default/files/Load_XML.png)