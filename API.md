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

### Login
**/api/auth/login**

Request: \
`{
    "loginName":"Tim",
    "password":"tim"
}`

Answer: \
`{
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJUaW0iLCJpYXQiOjE2NDY0Mjg5NjksImV4cCI6MTY0NjUxNTM2OX0.XViWQz08Sn5EGhEBjsgWSS7Hfc55KtkImnXRGvoMXYCA2pOh5fjdWrlTSvJabNpYMdOryXOn-0a_2VSXO4QUXg",
    "type": "Bearer",
    "id": 2,
    "loginName": "Tim",
    "email": "tlh@tlharken.de",
    "roles": []
}`

### Accounts

**/api/accounts**

Answer: \
`[
    {
        "Id": 1,
        "loginName": "Admin",
        "email": "admin@admin.admin",
        "flags": [],
        "roles": [
            "ADMIN"
        ]
    },
    {
        "Id": 2,
        "loginName": "Tim",
        "email": "tlh@tlharken.de",
        "flags": [],
        "roles": []
    }
]`


