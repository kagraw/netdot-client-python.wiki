If you get the below error message while using the Netdot REST API :

**InsecureRequestWarning: Unverified HTTPS request is being made. Adding certificate verification is strongly advised. See: https://urllib3.readthedocs.io/en/latest/advanced-usage.html#ssl-warnings**
  **InsecureRequestWarning**

Include the following lines in your code to get rid of this error message:

`import urllib3`

`urllib3.disable_warnings()`

and that should get rid of the error messages :)