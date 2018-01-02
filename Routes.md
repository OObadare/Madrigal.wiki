**Frontend Routes**
* /login 
* /signup 
* /home 
* /users/:userId
* /users/:userId/playlists
* /users/:userId/likes 
* /users/:userId/favorites
* /playlist/:playlistId
* /users/:userId/tracks

**API Routes**

***Users*** 
*  GET api/users - Search user?
*  POST api/users - Make a new account 

***Playlists*** 
*  GET /api/playlists - List Playlist
*  GET /api/playlists/:id - A single playlist
*  POST /api/playlists - Make a playlist
*  PATCH /api/playlists/:id - Edit Playlist
*  DELETE /api/playlists/:id - Remove Playlist 

***Likes***
* POST /api/users/likes - Like a Playlist
* DELETE /api/users/likes/:id - Remove Like





