```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Odin",
                email: odin@valhalla.io
                follower_ids: [],
                createdStationIds: [],
                followedStation_ids: [],
                playedTrackIds: []
            },
            12: {
                id: 12,
                username: "Freya",
                email: freya@ragnar.com,
                followerIds: [],
                createdStationIds: [],
                followedStationIds: [],
                playedTrackIds: []
            },
        },
        tracks: {
            11: {
                id: 11,
                title: 'Us',
                artistId: 27,
                albumId: 91,
                popularity: 21,
                genreId: 5
            },
            25: {
                id: 25,
                title: 'You Make My Dreams',
                artistId: 87,
                albumId: 123,
                ranking: 2,
                genreId: 7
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
            }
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
            }
        },
        playlists: {
            543: {
                id: 543,
                title: 'Best Playlist Ever', 
                userId: 9,
                trackIds: [],
                followerIds: []
            },
            455: {
                id: 455,
                title: 'Chicago Marathon Playlist', 
                userId: 126,
                trackIds: [],
                followerIds: []
            }
        },
        stations: {
            242: {
                id: 242,
                title: 'Taylor Swift Radio',
                trackId: 89,
                userId: 8,
                trackIds: [],
                followerIds: [],
                inputs: [
                    {
                        typeId: 9,
                        mediaId: 67
                    },
                    {
                        typeId: 23,
                        mediaId: 90
                    },
                ]
            },
            328: {
                id: 328,
                title: 'Coffee Shop Radio',
                genreId: 12,
                trackIds: [],
                followerIds: [],
                inputs: [
                    {
                        typeId: 9,
                        mediaId: 67
                    },
                    {
                        typeId: 23,
                        mediaId: 90
                    },
                ]
            }
        },
        genres: {
            1: {
                id: 1
                name: 'Alternative Rock'
            },
            2: {
                id: 8
                name: 'Folk Music'
            }
        },
        mediaTypes: {
            1: {
                id: 1
                type: 'artist'
            },
            2: {
                id: 2
                name: 'album'
            }
        },
        userFollows: {
            1: {
                id: 1
                userId: 3,
                followerId: 98
            },
            2: {
                id: 2
                userId: 3,
                followerId: 52
            }
        },
        playlistTracks: {
            byId: {
                    1: {
                        id: 1
                        playlistId: 543,
                        trackId: 11
                    },
                    2: {
                        id: 2
                        playlistId: 455,
                        trackId: 25
                    }
            },
            allIds: [1, 2]      
            
        },
        stationTracks: {
            byId: {
                    1: {
                        id: 1
                        playlistId: 543,
                        trackId: 11
                    },
                    2: {
                        id: 2
                        playlistId: 455,
                        trackId: 25
                    }
            },
            allIds: [1, 2]      
        },
        playlistFollows: {
            1: {
                id: 1
                playlistId: 543,
                followerId: 31
            },
            2: {
                id: 2
                playlistId: 455,
                followerId: 78
            }
        },
        stationFollows: {
            1: {
                id: 1
                stationId: 18,
                followerId: 36
            },
            2: {
                id: 2
                stationId: 45,
                followerId: 75
            }
        },
        albumFollows: {
            1: {
                id: 1
                albumId: 18,
                followerId: 36
            },
            2: {
                id: 2
                albumId: 45,
                followerId: 75
            }
        },
        artistFollows: {
            1: {
                id: 1
                artistId: 18,
                followerId: 36
            },
            2: {
                id: 2
                artistId: 45,
                followerId: 75
            }
        },
        userTrackHistory: {
            1: {
                id: 1
                userId: 3,
                trackId: 78,
                playCount: 7,
                rating: 0
            },
            2: {
                id: 2
                userId: 8,
                trackId: 26,
                playCount: 2,
                rating: -1
            }
        },
        stationCreatedFrom: {
            {
                id: 1
                stationId: 2, 
                mediaId: 59, 
                typeId: 2
            },
            {
                id: 2
                stationId: 6, 
                mediaId: 88, 
                typeId: 9
            }
        }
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
            userFollows: [],
            playlistTracks: [],
            playlistFollows: [],
            userTrackHistory: []
        }
    }
}
```