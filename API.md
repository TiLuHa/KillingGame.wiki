# The entire webapp uses REST for communication.

## Authentication
Let's start with creating an account by sending this data to **/api/auth/register**.

`{
    "loginName":"Tim",\
    "password":"tim",\
    "email":"tlh@tlharken.de"
}`

The given curl request is responding