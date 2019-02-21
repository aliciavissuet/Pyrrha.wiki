```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Odin",
        email: odin@valhalla.io
      },
      12: {
        id: 12,
        username: "Freya",
        email: freya@ragnar.com
      29: {
        id: 29,
        username: "Loki",
        email: lokiodinson@tricksters.edu,
      }
    },
    tracks: {
      11: {
        id: 11,
        title: 'Us',
        artist_id: 27,
        album_id: 91,
        ranking: 21,
        genre_id: 5

      },
      25: {
        id: 25,
        title: 'You Make My Dreams',
        artist_id: 87,
        album_id: 123,
        ranking: 2,
        genre_id: 7
      }
    },
    artists: {
      27: {
        id: 27,
        name: 'Regina Spektor'
      },
      61: {
        id: 61,
        name: 'The Smiths'
      },
    },
    albums: {
      88: {
        id: 88,
        title: 'Good News For People Who Love Bad News',
        popularity: 13,
        year: 2004
      },
      264: {
        id: 264,
        title: 'My Favourite Faded Fantasy',
        popularity: 1,
        year: 2014
      },
    },
    playlists: {
        byId: {
            543: {
                id: 543,
                name: 'Best Playlist Ever', 
                user_id: 9
            },
            455: {
                id: 455,
                name: 'Chicago Marathon Playlist', 
                user_id: 126
            },
        },
        allIds: [455, 543]
    }
      
    stations: {
       242: {
         id: 242,
         name: 'Taylor Swift Radio',
         track_id: 89
        },
      328: {
        id: 328,
        name: 'Coffee Shop Radio',
        genre_id: 12
      },
    },
    genres: {
      1: {
        id: 1
        name: 'Alternative Rock'
      },
      2: {
        id: 8
        name: 'Folk Music'
      },
    },
    user_follows: {
      1: {
        id: 1
        user_id: 3,
        follower_id: 98
      },
      2: {
        id: 2
        user_id: 3,
        follower_id: 52
      },
    },
    playlist_tracks: {
      1: {
        id: 1
        playlist_id: 543,
        track_id: 11
      },
      2: {
        id: 2
        playlist_id: 455,
        track_id: 25
      },
    },
    playlist_follows: {
      1: {
        id: 1
        playlist_id: 543,
        follower_id: 31
      },
      2: {
        id: 2
        playlist_id: 455,
        follower_id: 78
      },
    },
    station_follows: {
        1: {
        id: 1
        station_id: 18,
        follower_id: 36
      },
      2: {
        id: 2
        station_id: 45,
        follower_id: 75
      }, 
    },
    user_track_history: {
      1: {
        id: 1
        user_id: 3,
        track_id: 78,
        play_count: 7,
        rating: 0
      },
      2: {
        id: 2
        user_id: 8,
        track_id: 26,
        play_count: 2,
        rating: -1
      },
    },
  ui: {
    loading: true/false
  },
  session: {
      currentUser: 9
  }
  errors: {
    session: ["Incorrect username/password combination"],
    playlistForm: ["Title cannot be blank"],
    users: [],
    tracks: [],
    artists: [],
    albums: [],
    playlists: [],
    genres: [],
    user_follows: [],
    playlist_tracks: [],
    playlist: follows: [],
    user_track_history: []

  }
}
```