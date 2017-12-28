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
    * `SessionControlsContainer`
      * `SessionControls`
        * State: `session`
    * `SearchbarContainer`
      * `Searchbar`
        * State: `songs`, `artists`, `albums`
***

### MusicPlayer
* `MusicPlayer`
  * Components
    * `MusicPlayerContainer`
      * `MusicPlayer`
        * State: `playlist`
***
## Main
### Session
* `SessionFormContainer`
  * SessionForm`
    * Route: `/#/login` and `/#/signup`
    * State: `errors.login`
