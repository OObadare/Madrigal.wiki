**Functional Component Hierarchy**
---
**App** 
  * navbar
  * Main 
  * footer?


**NowPlaying(?)**
* Route: /#/playlist/id(?)
* State: track, volume(?)

**Session**

* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login


**PlaylistSearch**

* PlaylistSearchContainer + PlaylistSearchInput 
* PlaylistIndex
  * Route: /#/playlists 
  * State: tag, ui

**LikedPlaylists**
* PlaylistContainer + PlaylistIndex
  * route: /#/playlists 
  * State: playlist[:id], ui

**Playlist Upload** 
* ListParamsContainer 
  * Components: 
   * Image, Title, Description, Tag


* TracklistContainer
  * Components: 
   * tracklist, crate/tracksearch


**Show Playlist**

* InfoContainer 
  * Components: 
  * likedbar, tags, image

* TrackList
  * Components: 
  * TrackList
