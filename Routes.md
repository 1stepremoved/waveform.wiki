Frontend Routes

* `/sign_in`
* `/logout`
* `/stream`  - - - - - - - - - — - - - - - - homepage, with tracks from followed artists
* `/upload`  - - - - - - - - - — - - - - - - form for uploading tracks
* `/likes`   - - - - - - - - - — - - - - - - list of liked tracks 
* `/reposts` - - - - - - - - - — - - - - - - displays reposts for the current_user
* `/user/:id/tracks` - - - - - — - - - - - - default user page displaying all tracks
* `/user/:user_id/tracks/:track_id`  - - - - display page for a track
* `/user/:id/playlists`  - - - — - - - - - - displays playlists of the currently viewed user
* `/user/:user_id/playlists/:playlist_id`  - displays a playlist of the currently viewed user
* `/search?q=good%20music` - - — - - - - - - search query for all types
* `/search/tracks?q=good%20music`  - - - - - search query for only tracks
* `/search/users?q=good%20music` - - - - - - search query for only users
* `/search/playlists?q=good%20music` - - - - search query for only playlists