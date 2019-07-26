## Backend Routes


## HTML
```
GET / StaticPagesController#root
```
## API Endpoints
```
users

GET /api/users - return user information and for the Search feature
POST /api/users - sign up

session

POST /api/session - log in
DELETE /api/session - log out

songs

GET /api/songs - return songs 
GET /api/songs/:id - return a song

albums

GET /api/albums - return albums
GET /api/albums/:id - return an album

artists

GET /api/artists - return artists
GET /api/artists/:id - return an artist

playlists

GET /api/playlists - return playlists
GET /api/playlists/:id - return a playlist
POST /api/playlists - create a playlist
PATCH /api/playlists/:id - edit a playlist
DELETE /api/playlists/:id - remove a playlist

friendships

GET /api/friendships - return friends
POST /api/friendships - add a friend
DELETE /api/friendships - remove a friend
```


