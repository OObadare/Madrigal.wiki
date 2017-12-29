**Functional Component Hierarchy**
---
**App** 
  * navbar
  * Main 
  * footer?


**NowPlaying(?)**


**Session**

* SessionFormContainer + SessionForm
  * State: errors.login


**PlaylistSearch**

* PlaylistSearchContainer + PlaylistSearchInput 
* PlaylistIndex


**LikedPlaylists**
* PlaylistContainer + PlaylistIndex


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
