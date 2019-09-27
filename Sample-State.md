```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "PlayerOne",
        email: "playerisready@gmail.com"  
       }
      },
    Songs: {
      1: {
        id: 1,
        title: "CoolSong1",
        artist_id: 1,
        album_id: 1
      },
      2: {
        id: 2,
        title: "CoolSong2",
        artist_id: 2,
        album_id: 2
      },
      3: {
        id: 3,
        title: "CoolSong2",
        artist_id: 3,
        album_id: 3
      }
    },
    Likes: {
      1: {
        trackId: 1,
        UserId: 1,
      },
      2: {
        trackId: 2,
        UserId: 1,
      },
      3: {
        trackId: 3,
        UserId: 2,
      },
    },
    Artists: {
      1: {
        name: "Artist",
        bio: "Prolific cool Artist of the year",
        genre_id: 1
      },
      2: {
        name: "Sick Artist",
        bio: "Prolific Sick Artist of the year",
        genre_id: 2
      }
    },
    Playlists: {
      1: {
        title: "Cool Playlist",
        user_id: 2
      },
      2: {
        title: "Cool Playlist",
        user_id: 3
      }
     },
    Playlists_songs: {
      1: {
        playlist_id: 1,
        song_id: 1,
        position: 1
       },
      2: {
        playlist_id: 1,
        song_id: 2,
        position: 2
       },
      3: {
        playlist_id: 2,
        song_id: 1,
        position: 1
       }
     },
   Albums: {
      1: {
        name: "cool Album",
        type: "Album",
        artist_id: 2,
        year: 2016
      },
      2: {
        name: "sick EP",
        type: "EP",
        artist_id: 3,
        year: 2012
      },
     },
   Genres: {
      1: {
        id: 1,
        category: "Ambient"
       }
      2: {
        id: 2,
        category: "Hip Hop"
       }
      3: {
        id: 3,
        category: "Electronic"
       } 
     },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect login credentials"],
    Playlist_title: ["Playlist requires a title"],
  },
  session: { currentUserId: 25 }
}
```