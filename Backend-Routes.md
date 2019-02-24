#  HTML
**GET** `/` _StaticPagesController#root_
# API Endpoints
### Session
* **POST** `/api/session` - logs in a user
* **DELETE** `/api/session` - logs out a user

### User 
* **GET** `/api/users/:id` - return all info related to user including playlist, artist, and station follows
* **POST** `/api/users` - sign up and login new user

### Tracks
* **GET** `/api/tracks/:id` - return info related to a single song

### Albums
* **GET** `/api/albums/:id` - return info related to a single album

### Album Follows
* **POST** `/api/album-follows/:album_id` - follow album
* **DELETE** `/api/artist-follows/:album_id` -  unfollow album

### Playlists
* **GET** `/api/playlists/:id` - return info related to a single playlist
* **POST** `/api/playlists` - Add playlist to database
* **DELETE** `/api/playlists` - remove playlist from database

### Playlist Tracks
* **GET** `/api/playlist-tracks/:playlist_id` - Return all track ids for a given playlist
* **POST** `/api/playlist-tracks/:track_id` - Add track to playlist
* **DELETE** `/api/playlist-tracks/:track_id` - Remove track from playlist

### Playlist Follows
* **POST** `/api/playlist-follows/:playlist_id` - follow playlist
* **DELETE** `/api/artist-follows/:playlist_id` -  unfollow playlist

### Artists
* **GET** `/api/artists/:id` - return info related to a single artist

### Artist Follows
* **POST** `/api/artist-follows/:artist_id` - follow artist
* **DELETE** `/api/artist-follows/:artist_id` -  unfollow artist

### Stations
* **GET** `/api/stations/:id` - return info related to a single station
* **POST** `/api/stations` - Add station to database
* **DELETE** `/api/playlists` - remove station from database

### Station Follows
* **POST** `/api/station-follows/:station_id` - follow station
* **DELETE** `/api/station-follows/:station_id` -  unfollow station

## Search
* **GET** `/api/tracks/:search_term` - returns 0-2 tracks matching the search term
* **GET** `/api/albums/:search_term` - returns 0-2 albums matching the search term
* **GET** `/api/artists/:search_term` - returns 0-2 artists matching the search term
* **GET** `/api/playlists/:search_term` - returns 0-2 playlists matching the search term
* **GET** `/api/stations/:search_term` - returns 0-2 stations matching the search term