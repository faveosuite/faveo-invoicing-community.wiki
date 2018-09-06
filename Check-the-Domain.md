Description:
Check the access from authorized domain

URL: api/check-url
Parameters:

Name
Data Type
Required / Optional
Description
url
String
Required
Domain name of your application

HTTP Method: GET
Response Format: JSON
Response:
Return result success/fails

JSON Response Example:
Success Response :
{
  "result": "success"
}

Fails Response:
 {
  "result": "fails"
}
Error Response:
 {
  "error": "Undefined variable: s"
}
