```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Jim",
            },
            2: {
                id: 2,
                username: "Anne",
            },
            3: {
                id: 3,
                username: "Peter",
            }
        },
        songs: {
            1: {
                id: 1,
                title: "Style",
                album_id: 1,
                url: "https://lasdf.com"
            },
            2: {
                id: 2,
                title: "Want To",
                album_id: 2,
                url: "https://assfd.com"
            },
            3: {
                id: 3,
                title: "We Rise",
                album_id: 3,
                url: "https://oisfd.com"
            }
        },
        albums: {
            1: {
                id: 1,
                name: "1989",
                url: "https://asdfoi.com"
            },
            2: {
                id: 2,
                name: "Want To",
                url: "https://asdfoi.com"
            },
            3: {
                id: 3,
                name: "We Rise",
                url: "https://asdfoi.com"
            }
        },
        artists: {
            1: {
                id: 1,
                name: "Taylor Swift",
                url: "https://asdflk.com"
            },
            2: {
                id: 2,
                name: "Dua Lipa",
                url: "https://asdflk.com"
            },
            3: {
                id: 3,
                name: "San Holo",
                url: "https://asdflk.com"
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
        },
        playlistings: {
            1: {
                id: 1,
                song_id: 1,
                playlist_id: 1
            },
            2: {
                id: 2,
                song_id: 2,
                playlist_id: 2
            }
        },
        follows: {
            1: {
                id: 1,
                user_id: 1,
                playlist_id: 1
            },
            2: {
                id: 2,
                user_id: 1,
                playlist_id: 2
            }
        },
        friendships: {
            1: {
                id: 1,
                user1_id: 1,
                user2_id: 2
            },
            2: {
                id: 2,
                user1_id: 1,
                user2_id: 3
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