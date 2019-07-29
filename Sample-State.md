``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "fireapp",
        email: "fire-email@gmail.com",
        img_url: "unknown.com",
        tracks_id: [2, 5, 7],
        playlists_id: [1, 3, 5]
        comment_id: [1, 2, 6],
        following_id: [1, 7, 9]
      }
      
      2: {
        id: 2,
        name: "eurphoricapp",
        email: "be-basic@gmail.com",
        img_url: ""
        playlists_id: []
        tracks_id: []
        comment_id: []
        following_id: [2, 5, 7]
      }  
    }
  tracks: {
    1: {
      id: 1
      uploader_id: 1,
      song_url: "aws.server/music/404",
      image_url: "aws.server/appacademy_logo/422
    } 
    1: {
      id: 1
      uploader_id: 1,
      song_url: "aws.server/music/404",
      image_url: "aws.server/appacademy_logo/422
    }
    2: {
      id: 2
      uploader_id: 1,
      song_url: "aws.server/music/500",
      image_url: "aws.server/appacademy_logo/dogs"
    }
  }
  playlist: {
    1: {
      id: 1,
      tracks_id: [1, 2, 3, 4]
    }
  }
  comments: {
   1: {
     id: 1
     body: "fire music brah!"
   }
   2: {
     id: 2
     body: "true that music pretty lit"
   }
  }
}
