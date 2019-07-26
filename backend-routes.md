## Backend Routes


## HTML
```
GET / StaticPagesController#root
```
## API Endpoints
```
users

GET /api/users - returns the user information and for the Search feature
POST /api/users - sign up

session

POST /api/session - log in
DELETE /api/session - log out

songs

GET /api/songs - returns songs 
GET /api/songs/:id - returns a song

albums

GET /api/albums - returns albums
GET /api/albums/:id - returns an album

artists

GET /api/artists - returns artists
GET /api/artists/:id - returns an artist

playlists

GET /api/playlists - returns playlists
GET /api/playlists/:id - returns a playlist
POST /api/playlists - create a playlist
PATCH /api/playlists/:id - edit a playlist
DELETE /api/playlists/:id - remove a playlist

friendships

GET /api/friendships - returns friends
POST /api/friendships - add a friend
DELETE /api/friendships - remove a friend
```


