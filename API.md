# The entire webapp uses REST for communication.

### Register
**/api/auth/register**.

`{
    "loginName":"Soap",
    "password":"tim",
    "email":"tlh@tlharken.de"
}`

The server answers with the new created user. Note, that the user is not logged in yet

`{
    "Id": 2,
    "loginName": "Tim",
    "email": "tlh@tlharken.de",
    "flags": [],
    "roles": []
}`