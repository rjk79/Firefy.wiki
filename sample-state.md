```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Jim",
                friend_ids: [2, 3],
                followed_playlist_ids: [2],
                playlist_ids: [1]
            },
            2: {
                id: 2,
                username: "Anne",
                friend_ids: [1]
                followed_playlist_ids: [1],
                playlist_ids: [2]
            },
            3: {
                id: 3,
                username: "Peter",
                friend_ids: [1],
                followed_playlist_ids: [],
                playlist_ids: []
            }
        },
        songs: {
            1: {
                id: 1,
                title: "Style",
                album_id: 1
            },
            2: {
                id: 2,
                title: "Want To",
                album_id: 2
            },
            3: {
                id: 3,
                title: "We Rise",
                album_id: 3
            }
        },
        albums: {
            1: {
                id: 1,
                name: "1989",
                artist_id: 1,
                song_ids: [1]
            },
            2: {
                id: 2,
                name: "Want To",
                artist_id: 2,
                song_ids: [2]
            },
            3: {
                id: 3,
                name: "We Rise",
                artist_id: 3,
                song_ids: [3]
            }
        },
        artists: {
            1: {
                id: 1,
                name: "Taylor Swift",
                album_ids: [1]
            },
            2: {
                id: 2,
                name: "Dua Lipa",
                album_ids: [2]
            },
            3: {
                id: 3,
                name: "San Holo",
                album_ids: [3]
            }
        },
        playlists: {
            1: {
                id: 1,
                user_id: 1,
                name: "Summer Feels"
                song_ids: [1, 2, 3]
            },
            2: {
                id: 2,
                user_id: 2,
                name: "Drifting",
                song_ids: [1, 2]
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