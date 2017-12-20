### Functional Component Hierarchy
* `App`
  * `Navbar`
    * `SearchBar`
  * `MusicPlayer`
  * `Main`

***
### Navbar
* `Navbar`
  *  Components
    * `SessionControlsContainer` and `SessionControls`
      * State: `session`
    * `SearchbarContainer` and `Searchbar`
      * State: `songs`, `artists`, `albums`
***

### MusicPlayer
* `MusicPlayer`
  * Components
    * `MusicPlayerContainer` and `MusicPlayer`
      * State: `playlist`
***
## Main
### Session
* `SessionFormContainer` and `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`
