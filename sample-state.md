```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Jim",
                friend_ids: [2, 3],
                followed_album_ids: [2],
                playlist_ids: [1]
            },
            2: {
                id: 2,
                username: "Anne",
                friend_ids: [1]
                followed_album_ids: [1],
                playlist_ids: [2]
            },
            3: {
                id: 3,
                username: "Peter",
                friend_ids: [1],
                followed_album_ids: [],
                playlist_ids: []
            }
        },
        songs: {
            1: {
                id: 1,
                title: "Style",
                album_id: 1,
                path: "https://lasdf.com"
            },
            2: {
                id: 2,
                title: "Want To",
                album_id: 2,
                path: "https://assfd.com"
            },
            3: {
                id: 3,
                title: "We Rise",
                album_id: 3,
                path: "https://oisfd.com"
            }
        },
        albums: {
            1: {
                id: 1,
                name: "1989",
                image_url: "https://asdfoi.com"
                songs_ids: [1, 2]
            },
            2: {
                id: 2,
                name: "Want To",
                image_url: "https://asdfoi.com"
                songs_ids: [2]
            },
            3: {
                id: 3,
                name: "We Rise",
                image_url: "https://asdfoi.com"
                songs_ids: []
            }
        },
        artists: {
            1: {
                id: 1,
                name: "Taylor Swift",
                image_url: "https://asdflk.com"
            },
            2: {
                id: 2,
                name: "Dua Lipa",
                image_url: "https://asdflk.com"
            },
            3: {
                id: 3,
                name: "San Holo",
                image_url: "https://asdflk.com"
            }
        },
        playlists: {
            1: {
                id: 1,
                user_id: 1,
                name: "Summer Feels"
            },
            2: {
                id: 2,
                user_id: 2,
                name: "Drifting"
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password"]
    },
    session: { currentUserId: 1}
}
```