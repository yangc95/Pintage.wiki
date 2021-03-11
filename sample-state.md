```javascript

{
    entities : {
        users : {
            byId : {
                "user1" : {
                    username : "user1",
                    email: "user1@gmail.com"
                 },
                 "user2" : {
                     username : "user2",
                     email: "user2@gmail.com"
                 }     
            },
            allIds : ["user1", "user2"]
        },
        pins : {
            byId : {
                "pin1" : {
                    title : "Pin 1",
                    about : "This is the first pin",
                    imageUrl : "food.jpeg",
                    user_id : "user1"
                },
                "pin2" : {
                    title : "Pin2",
                    about : "This is the second pin",
                    imageUrl : "food1.jpeg",
                    user_id : "user2"
                }
          },
          allIds : ["pins1", "pins2"]
        },
        boards : {
            byId : {
                "board1" : {
                    name : "Board1",
                    user_id : "user1",
                    pin_id: "pin1"
               }
            },
            allIds : ["board1", "board2"]
        },
        follows : {
            byId : {
                "follow1" : {
                    following_id : user1,
                    followed_id : user2,
                    board_id: board1                
                },
                "follow2" : {
                    following_id : user1,
                    followed_id : null,
                    board_id: board1
                },
                "follow3" : {
                    following_id : user1,
                    followed_id : user3,
                    board_id: null
                }
            }, 
            allIds : ["follow1", "follow2"]
            }
        }
    },
    ui : {
        date : new Date(),
        loading : {}
    },
    errors: {
        
    }
    session : {
        currentUser : user1
    }
    
}

```


