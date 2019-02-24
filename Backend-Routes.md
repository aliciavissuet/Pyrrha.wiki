#  HTML
**GET** `/` _StaticPagesController#root_
# API Endpoints
### Session
* **POST** `/api/session` - logs in a user
* **DELETE** `/api/session` - logs out a user

### User 
* **GET** `/api/users/:id` - return all info related to user including playlist, artist, and station follows
* **POST** `/api/users` - sign up and login new user

//do I need these?
* **GET** `/api/users/:id/playlists` - returns index of all playlists a user is following/created
* **GET** `/api/users/:id/albums` - returns index of all albums a user is following
* **GET** `/api/users/:id/artists` - returns index of all artists a user is following
* **GET** `/api/users/:id/stations` - returns index of all playlists a user is following

### Tracks
* **GET** `/api/tracks` - return all relevant tracks (filtered by params)
* **GET** `/api/tracks/:id` - return info related to a single song

### Albums
* **GET** `/api/albums` - return all relevant albums (filtered by params)
* **GET** `/api/albums/:id` - return info related to a single album

### Album Follows
* **POST** `/api/album-follows/:album_id` - follow album
* **DELETE** `/api/artist-follows/:album_id` -  unfollow album

### Playlists
* **GET** `/api/playlists` - return all playlists
* **GET** `/api/playlists/:id` - return info related to a single playlist
* **POST** `/api/playlists` - Add playlist to database
* **DELETE** `/api/playlists` - remove playlist from database

### Playlist Tracks
* **POST** `/api/playlist-tracks/:track_id` - Add track to playlist
* **DELETE** `/api/playlist-tracks/:track_id` - Remove track from playlist

### Playlist Follows
* **POST** `/api/playlist-follows/:playlist_id` - follow playlist
* **DELETE** `/api/artist-follows/:playlist_id` -  unfollow playlist

### Artists
* **GET** `/api/artists` - return all relevant artists
* **GET** `/api/artists/:id` - return info related to a single artist

### Artist Follows
* **POST** `/api/artist-follows/:artist_id` - follow artist
* **DELETE** `/api/artist-follows/:artist_id` -  unfollow artist

### Stations
* **GET** `/api/stations` - return all relevant stations
* **GET** `/api/stations/:id` - return info related to a single station
* **POST** `/api/stations` - Add station to database
* **DELETE** `/api/playlists` - remove station from database

### Station Follows
* **POST** `/api/station-follows/:station_id` - follow station
* **DELETE** `/api/station-follows/:station_id` -  unfollow station