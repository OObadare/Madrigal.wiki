**Functional Component Hierarchy**
---
**App** 
  * navbar
  * Main 
  * footer?


**NowPlaying(?)**
* State: track, volume(?)

**Session**

* SessionFormContainer + SessionForm
  * State: errors.login


**PlaylistSearch**

* PlaylistSearchContainer + PlaylistSearchInput 
* PlaylistIndex
  * State: tag, ui

**LikedPlaylists**
* PlaylistContainer + PlaylistIndex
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
