#  HTML
**GET** `/` _StaticPagesController#root_
# API Endpoints
### Session
* **POST** `/api/session` - logs in a user
* **DELETE** `/api/session` - logs out a user

### User 
* **GET** `/api/user/:id` - return all info related to user including playlist, artist, and station follows
* **POST** `/api/users` - sign up and login new user

### Tracks
* **GET** `/api/tracks` - return all relevant tracks (filtered by params)
* **GET** `/api/songs/:id` - return info related to a single song

### Albums
* **GET** `/api/albums` - return all relevant albums (filtered by params)
* **GET** `/api/albums/:id` - return info related to a single album

### Playlists
* **GET** `/api/playlists` - return all playlists
* **GET** `/api/playlists/:id` - return info related to a single playlist
* **POST** `/api/playlists` - Add playlist to database
* **DELETE** `/api/playlists` - remove playlist from database

### Playlist Tracks
* **POST** `/api/playlist-tracks/:track_id` - Add track to playlist
* **DELETE** `/api/playlist-tracks/:track_id` - Remove track from playlist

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
* **POST** `/api/station-follows/:station_id` - save station
* **DELETE** `/api/station-follows/:station_id` -  unsave station