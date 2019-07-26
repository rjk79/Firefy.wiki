## Frontend Routes

* Root
  * App
    * NavBar
    * Main Component
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /album/:albumId
  * AlbumComponent
    * SongsComponent
* /artist/:artistId
  * ArtistComponent
    * SongsComponent
* /playlist/:playlistId
  * PlaylistComponent
    * SongsComponent
* /search
  * SearchComponent
    * SongsComponent
    * AlbumsComponent
    * ArtistsComponent
* /friends
  * FriendsComponent
* /friends/:friendId
  * FriendComponent
    * SongsComponent

