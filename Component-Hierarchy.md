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
