# FE

`/login`  
`/signup`  
`/dms` - shows friends list  
`/dms/:dmId` - shows a particular dm  
`/server/:serverId/:channelId` - shows a server and a channel. it always defaults to the first channelId  

# BE
## Users

`GET /api/users` - returns users filtered by `data/params`   
`POST /api/users` - signup  

## Servers/Channels  

`GET /api/servers` - returns servers that current user is part of  
`GET /api/servers/:id` - returns a server and related channels  
`POST /api/servers` - creates a new server  
`POST /api/servers/:server_id/channel` - Creates a new Channel under a server id  
`PATCH /api/servers/:id` - updates a server  
`PATCH /api/channels/:id` - updates a channel  
`DELETE /api/servers/:id` - deletes a server  
`DELETE /api/channel/:id` - deletes a channel  

## DMs

`GET /api/dms` - returns dms that current user is part of  
`POST /api/dms` - creates a new dm

## Message

`GET /api/messages` - returns messages based on `data/params`  
`POST /api/messages` - adds a new message


