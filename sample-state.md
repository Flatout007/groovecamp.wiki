```es6
 {   
   entities:{
        users:{
            1:{id: 1, username: 'tim007', artistCheck: false},
            10:{id: 10, username: 'Singing Banana', artistCheck: true}
        },
        albums:{
            1:{ title: 'War On Bananas', 
                duration: '57:00', 
                release: '2000', 
                genre: 'pop',
                artist_id: [1,10],
                //song_id: [1] //  => not sure if I need this
            },
            2:{ title: 'War On Apples', 
            duration: '56:43', 
            release: '2000', 
            genre: 'pop',
            artist_id: [1],
            }
            //song_id: [1] // => not sure if I need this
        },
        songs:{
            1:{ title: 'bananas', 
                duration: '2:43', 
                release: '2000', 
                genre: 'pop',
                artist_id: [1],
                album_id: [1]
            },
            2:{ title: 'apples', 
            duration: 3:01, 
            release: '2000', 
            genre: 'pop',
            artist_id: [10],
            album_id: [2]
            }
        }
    },
    session:{
        session: { currentUserId: 1 }
    },
    ui:{
        darkMode: true/false,
    },
    errors:{
        login: ["Incorrect username/password combination"],
        search: ["Could not find what you were looking for"],
    }
   }
 }
```