```
{
entities: {
playlists:{
   1: { 
       id: 1, 
       title: "Rainy Day Rock", 
       description: "Rock out when it's wet out - a playlist",
       dj_id: 12,
       user_likes: [2, 5, 7, 8],
       track_list: [399, 527, 5...],
   }
   2: {
       id: 2,
       title: "Volt Tackle!",
       description: "A playlist for our favorite electric mouse tho",
       dj_id: 52, 
       user_likes: [2, 17, 4],
       track_list: [212, 5902, 12], 
   }
}
users: {
  11: {
     id: 11,
     username: WryWren,
     image_url: whateverimgur.com 
     made_playlists: [5, 9, 23],
     liked_playlists: [39, 82, 45, 7],
     favorite_tracks: [9, 200, 512]
  }
},
ui: {
     loading: true/false,
     playing: true/false, 
},
errors: {
     login: ["bad authentication"],
     playlist: ["not enough songs"/"Too many songs by the same artist"]
},
session: {
     id: 28,
     username: "CherryTornado",
     img_url: whatever_url
}


```