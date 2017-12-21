
`/login`  
`/signup`  
`/dms` - shows friends list  
`/dms/:dmId` - shows a particular dm  
`/server/:serverId/:channelId` - shows a server and a channel. it always defaults to the first channelId  
  
## Users

`GET /api/users` - returns users filtered by data/params  
`POST /api/users` - signup  

## Servers/Channels  

`GET /api/servers` - returns servers and related channels filtered by data/params  
`GET /api/servers/:id` - returns a server and related channels
`POST /api/servers`

## DMs

