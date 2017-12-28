### Functional Component Hierarchy
* `App`
  * `Navbar`
    * `SearchBar`
  * `MusicPlayer`
  * `Main`

***
### Navbar
* Components
  * `SessionControlsContainer`
    * `SessionControls`
      * State: `session`
  * `SearchbarContainer`
    * `Searchbar`
      * State: `songs`, `artists`, `albums`
***

### MusicPlayer
* Components
  * `MusicPlayerContainer`
    * `MusicPlayer`
      * State: `currentPlaylist`
***
## Main
### Session
* `SessionFormContainer`
  * SessionForm`
    * Route: `/#/login` and `/#/signup`
    * State: `errors.login`
