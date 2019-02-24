# Component Hierarchy
* Root
  * App **(when logged in)**
    * navbar (logout, search bar, links to dashboard and what is currently playing)
    * main component (i.e., dashboard, show page for playlist, artist, station, or track)
    * music player
  * App **(when logged out)**
    * main component (sign in or sign up)

# Routes
## User authentication
* /login
  * SessionForm
* /signup
  * NewUserForm
## Main Components
* /my-music (dashboard)
  * recently played playlists, stations and albums 
  * index of all collected albums, artists, playlists and stations
* /my-music/playlists
  * RecentlyPlayed (index of recently played playlists, stations, and albums)
  * AddedContent (index of user curated playlists) 
* /my-music/artists
  * RecentlyPlayed (index of recently played playlists, stations, and albums)
  * AddedContent (index of user curated artists)
* /my-music/albums
  * RecentlyPlayed (index of recently played playlists, stations, and albums)
  * AddedContent (index of user curated albums)
* /my-music/stations
  * RecentlyPlayed (index of recently played playlists, stations, and albums)
  * AddedContent (index of user curated stations)
## Show Pages (still displaying navbar and music player)
* /playlists/:playlistId
  * PlaylistImage
  * PlaylistToolbar (edit name, play, delete/follow/unfollow)
  * PlaylistInfo (creator, number of tracks)
  * TracksIndex
    * TracksIndexItem 
* /stations/:stationId
  * StationImage (of primary variety used to create station)
  * StationToolbar (edit name, play, delete/follow/unfollow)
  * StationAddVariety (search bar to add artist or song to influence how the station is generated) 
* /albums/:albumId
  * AlbumImage
  * AlbumToolbar (play, follow/unfollow)
  * AlbumInfo (artist, year, number of tracks)
  * TracksIndex
    * TracksIndexItem 
* /artists/:artistId
  * ArtistImage
  * ArtistToolbar (play top-songs, follow/unfollow, create station)
  * ArtistInfo (artist, year, number of tracks)
  * TracksIndex (of 10 top songs)
    * TracksIndexItem 
* /tracks/:trackId
  * AlbumImage
  * TrackToolbar (play, create station,)
  * ArtistInfo (artist, year, number of tracks)
  * SimilarTracksIndex (of 5 similar songs)
    * TracksIndexItem 