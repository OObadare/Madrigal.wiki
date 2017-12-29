```
{
entities: {
playlists:{
   1: { 
       id: 1, 
       title: "Rainy Day Rock", 
       description: "Rock out when it's wet out - a playlist",
       djId: 12,
       userLikes: [2, 5, 7, 8],
       trackIds: [399, 527, 5...],
   }
   2: {
       id: 2,
       title: "Volt Tackle!",
       description: "A playlist for our favorite electric mouse tho",
       djId: 52, 
       userLikes: [2, 17, 4],
       trackIds: [212, 5902, 12], 
   }
}
users: {
  11: {
     id: 11,
     userName: WryWren,
     imageUrl: whateverimgur.com 
     madePlaylists: [5, 9, 23],
     likedPlaylists: [39, 82, 45, 7],
     favoriteTracks: [9, 200, 512]
  }
},
ui: {
     loading: true/false,
     playing: true/false, 
     errors: errors,
     dropdown: toggle/untoggle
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