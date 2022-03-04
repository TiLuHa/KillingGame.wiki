# The entire webapp uses REST for communication.

### Register
**/api/auth/register**


Request: \
`{
    "loginName":"Soap",
    "password":"tim",
    "email":"tlh@tlharken.de"
}`

Answer: \
`{
    "Id": 2,
    "loginName": "Tim",
    "email": "tlh@tlharken.de",
    "flags": [],
    "roles": []
}`