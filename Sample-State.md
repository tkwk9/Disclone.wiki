WIP

```
{
  entities: {
    users: {
      2: {
        id: 2,
        email: 'bob@bob.com',
        username: 'bob',
        online: 'true'
      }
    }
    servers: {
      3: {
        id: 3,
        name: "17L",
        shortenedName: '17'
        imageURL: 'https://preview.ibb.co/mzydN6/17L.jpg',
        membersIds: [1,2,3],
        channelsIds: [12,13,18]
      },
      4: {
        id: 4,
        name: "Dota2",
        shortenedName: 'D2'
        imageURL: '',
        membersIds: [1,2,4],
        channelsIds: [15,20]
      }
    },
    channels: {
      15: {
        id: 15,
        name: 'general',
        serverId: 4,
        chatLogIds: [2,5,9,10,13,15,19,20,22,24,28]
      },
      20: {
        id: 20,
        name: 'random',
        serverId: 4,
        chatLogIds: [3,4,6,7]
      }
    },
    directMessages: {
      2: {
        id: 2,
        participantIds: [1,2],
        chatLogIds: [8,9,11,12]
      }
    },
    chatLogs: {
      3: {
        id: 3,
        authorId: 1,
        content: 'lol'
      },
      4: {
        id: 4,
        authorId: 2,
        content: 'wat'
      }
    }
  }
}
```