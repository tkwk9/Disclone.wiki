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
        chatLogIds: [2,5,9,10,13,15,19,20,22,24,28],
        ord: 0
      },
      20: {
        id: 20,
        name: 'random',
        serverId: 4,
        chatLogIds: [3,4,6,7],
        ord: 1
      }
    },
    directMessages: {
      2: {
        id: 2,
        participantIds: [1,2],
        chatLogIds: [8,9,11,12],
        ord: 0
      }
    },
    chatLogs: {
      3: {
        id: 3,
        authorId: 1,
        content: 'lol',
        timestamp: '2017-12-20 18:55:38'
      },
      4: {
        id: 4,
        authorId: 2,
        content: 'wat',
        timestamp: '2017-12-20 18:55:52'
      }
    }
  },
  currentUser: {
    id: 1,
    email: 'rob@rob.com',
    username: 'rob',
    serverIds: [3,4],
    dmIds: [2],
    friendIds: [2],
    serverListMap: [[1,3],[2,4]]
  },
  ui: {
    errors: {
      tbd: ['tbd']
    },
    selector: {
      selectedServer: 2,
      selectedNavComp: 0
    }
  }
}
```