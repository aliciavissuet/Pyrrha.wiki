## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed         |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed         |
* index on `email, unique: true`
* index on `username`
* index on `session_token`
* `has_many` `followed_playlists` through `playlist_follows`
* `has_many` `followed_artists` through `artist_follows`
* `has_many` `followed_albums` through `album_follows`
* `has_many` `created_stations`
* `has_many` `followed_stations` through `station_follows`


## `tracks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed              |
| `album_id`      | integer       | not null, indexed, foreign key |
| `popularity`    | integer       | not null                       |
| `genre_id`      | integer       | not null, indexed, foreign key |
* index on `album_id`
* index on `genre_id`
* `belongs_to` `album`
* `belongs_to` `genre`

## `artists`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
* index on `name`

## `albums`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null, indexed     |
| `popularity`    | integer       | not null              |
| `year`          | integer       |                       |
* index on `title`

## `playlists`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed              |
| `user_id`       | integer       | not null, indexed, foreign key |
* index on `user_id`
* index on `title`
* `belongs_to` `user`
* `has_many` `tracks` through `playlist_tracks`
* `has_many` `followers` through `playlist_follows`

## `stations`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed              |
| `user_id`       | integer       | not null, foreign_key, indexed |
* index on `title`
* index on `user_id`
* `belongs_to` `user`
* `has_many` `tracks` through `station_tracks`
* `has_many` followers through `station_follows`
* `has_many` `inputs` through `station_created_from`

## `genres`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
* index on `name`

## `media_types`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `type`          | string        | not null              |
* `id_type` model should validate `type` column for `inclusion in: ['artist', 'album', 'track', 'genre']`

## `playlist_tracks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `playlist_id`   | integer       | not null, indexed, foreign key |
| `track_id`      | integer       | not null, indexed, foreign key |
* index on `playlist_id`
* index on `track_id`
* `belongs_to` `playlist`
* `belongs_to` `track`

## `station_tracks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `station_id`    | integer       | not null, indexed, foreign key |
| `track_id`      | integer       | not null, indexed, foreign key |
* index on `station_id`
* index on `track_id`
* `belongs_to` `station`
* `belongs_to` `track`

## `playlist_follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `playlist_id`   | integer       | not null, indexed, foreign key |
| `follower_id`   | integer       | not null, indexed, foreign key |
* index on `[:playlist_id, :follower_id], unique: true`
* `belongs_to` `follower` (user)
* `belongs_to` `playlist`

## `station_follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `station_id`    | integer       | not null, indexed, foreign key |
| `follower_id`   | integer       | not null, indexed, foreign key |
* index on `[:station_id, :follower_id], unique: true`
* `belongs_to` `follower` (user)
* `belongs_to` `station`

## `album_follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `album_id`      | integer       | not null, indexed, foreign key |
| `follower_id`   | integer       | not null, indexed, foreign key |
* index on `[:album_id, :follower_id], unique: true`
* `belongs_to` `follower` (user)
* `belongs_to` `album`

## `artist_follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `artist_id`      | integer       | not null, indexed, foreign key |
| `follower_id`   | integer       | not null, indexed, foreign key |
* index on `[:artist_id, :follower_id], unique: true`
* `belongs_to` `follower` (user)
* `belongs_to` `artist`

## `user_track_history`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `track_id`      | integer       | not null, indexed, foreign key |
| `play_count`    | integer       | not null, default: 0           |
| `rating`        | integer       | not null, default: 0           |
* `user_track_history` model should validate `rating` column for `inclusion in: [-1 (thumbs down), 0, -1 (thumbs up)]`
* index on `[:user_id, :track_id], unique: true`
* `belongs_to` `user`
* `belongs_to` `track`

## `station_created_from`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `station_id`    | integer       | not null, foreign key |
| `media_id`      | integer       | not null, foreign key |
| `type_id`       | integer       | not null, foreign key |
* index on `[:station_id, :media_id, type_id], unique: true`
* `belongs_to` `station`
* `belongs_to` `media_type`
* `belongs_to` `media_instance`
