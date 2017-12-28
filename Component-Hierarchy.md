## Functional Component Hierarchy
* `App`
  * `Navbar`
    * `SearchBar`
  * `Main`
  * `MusicPlayer`

***
### Navbar
* Components
  * `SessionControlsContainer`
    * `SessionControls`
      * State: `session`
  * `SearchbarContainer`
    * `Searchbar`
      * State: `songs`, `artists`, `albums`
  * `UserNav`
***

### MusicPlayer
* Components
  * `MusicControlsContainer`
    * `MusicControls`
      * State: 'queue'
  * `QueueContainer`
    * `Queue`
      * State: `queue`
***
## Main
### Session
* `SessionFormContainer`
  * SessionForm`
    * Route: `/#/login` and `/#/signup`
    * State: `errors.login`

### Stream
* `TrackIndexContainer`
  * TrackIndex`
    * State: `tracks`, `users`
    * `TrackIndexItemContainer`
      * `TrackIndexItem`
      * State: `tracks`, `users`

### User Show Page
* `UserProfileContainer`
  * `UserProfile`
    * State: `users`
* `UserShowIndex`
  * State: `tracks`, `users`
  * `TrackContainer`
    * `Track`
    * State: `tracks`, `users`
  * `PlaylistContainer`
    * `Playlist`
    * State: `playlists`, `users`

### Search Page
* `ResultsIndexContainer`
  * State: `tracks`, `users`
  * `TrackContainer`
    * `Track`
    * State: `tracks`, `users`
  * `PlaylistContainer`
    * `Playlist`
    * State: `playlists`, `users`
  * `UserContainer`
    * `User`
    * State: `users`
