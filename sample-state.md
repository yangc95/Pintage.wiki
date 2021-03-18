```javascript

{
    entities : {
        users : {
            1 : {
                id: 1,
                username : 'user1',
                email: 'user1@gmail.com',
                pins: [1, 3],
                boards: [1],
                followers: [2, 3]
            },
            2 : {
                id: 2,
                username : 'user2',
                email: 'user2@gmail.com',
                pins: [2],
                boards: [2],
                followers: [1]     
            }
        },
        pins : {
            1 : {
                id: 1,
                title : "Pin 1",
                about : "This is the first pin",
                imageUrl : "food.jpeg",
                user_id : 1
            },
            2 : {
                id: 2,
                title : "Pin2",
                about : "This is the second pin",
                imageUrl : "food1.jpeg",
                user_id : 2
            }
        },
        boards : {
            1 : {
                id: 1,
                name : "Board1",
                user_id : 1,
                pins: [1, 2, 3, 4],
                followers: [1, 2]
            }
        },
        follows : {
            1 : {
                id: 1,
                following_id : 1,
                followed_id : 2,
                board_id: 1                
            },
            2 : {
                id: 2,
                following_id : 1,
                followed_id : null,
                board_id: 1
            },
            3 : {
                id: 3,
                following_id : 1,
                followed_id : 3,
                board_id: null
            }
        }
    },
    ui : {
        loading : {}
    },
    errors: {
        session : []
    },
    session : {
        id : 1
    }
}

```


