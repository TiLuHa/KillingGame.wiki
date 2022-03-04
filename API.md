### Register
**POST /api/auth/register** \
`{
    "loginName":"Soap",
    "password":"tim",
    "email":"tlh@tlharken.de"
}`

### Login
**POST /api/auth/login** \
`{
    "loginName":"Tim",
    "password":"tim"
}`

### Accounts

**GET /api/accounts**\
Admin rights needed

### Account

**GET /api/accounts/{id}**\
Admin rights or authenticated as this account

### KillingMethods

**GET /api/killingmethods**\
Admin rights needed

### Add KillingMethod

**POST /api/killingmethods**\
Admin rights needed \
`{
    "description":"Leberhaken",
    "gameUnique":false
}`

### KillingMethod

**GET /api/killingmethods/{Id}**\
Admin rights needed

### Games

**GET /api/games**\
Admin rights needed

### Create Game

**POST /api/games/**\
User rights needed \
`{
    "name": "Test"
}`

### Join Game

**POST /api/games/{code}** \
User rights needed \
`{
    "claimLeaderShip": true,
    "nickName": "adminNickName"
}`


