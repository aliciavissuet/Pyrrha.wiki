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
* `has_many` `created_stations`
* `has_many` `followers` through `user_follows`
* `has_many` `users_following` through `user_follows`
* `has_many` `followed_stations` through `station_follows`
* `has_many` `followed_playlists` through `playlist_follows`
* `has_one` `track_history` (for each track played) through `user_track_history`
* `has_many` `followed_artists` through `artist_follows`
* `has_many` `followed_albums` through `album_follows`

## `tracks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed              |
| `album_id`      | integer       | not null, indexed, foreign key |
| `popularity`    | integer       | not null                       |
| `genre_id`      | integer       | not null, indexed, foreign key |
* `album_id` references `albums`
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
* `user_id` references `users`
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
* `user_id` references `users`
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

## `user_follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `follower_id`   | integer       | not null, indexed, foreign key |
* `user_id` references users
* `follower_id` references `users`
* index on `[:user_id, :follower_id], unique: true`
* `belongs_to` `user`

## `playlist_tracks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `playlist_id`   | integer       | not null, indexed, foreign key |
| `track_id`      | integer       | not null, indexed, foreign key |
* `playlist_id` references `playlists`
* `track_id` references `tracks`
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
* `station_id` references `stations`
* `track_id` references `tracks`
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
* `playlist_id` references `playlists`
* `follower_id` references `users`
* index on `[:playlist_id, :follower_id], unique: true`
* `belongs_to` `follower` (user)
* `belongs_to` `playlist`

## `station_follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `station_id`    | integer       | not null, indexed, foreign key |
| `follower_id`   | integer       | not null, indexed, foreign key |
* `station_id` references `stations`
* `follower_id` references `users`
* index on `[:station_id, :follower_id], unique: true`
* `belongs_to` `follower` (user)
* `belongs_to` `station`

## `album_follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `album_id`      | integer       | not null, indexed, foreign key |
| `follower_id`   | integer       | not null, indexed, foreign key |
* `album_id` references `albums`
* `follower_id` references `users`
* index on `[:album_id, :follower_id], unique: true`
* `belongs_to` `follower` (user)
* `belongs_to` `album`

## `artist_follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `artist_id`      | integer       | not null, indexed, foreign key |
| `follower_id`   | integer       | not null, indexed, foreign key |
* `artist_id` references `artists`
* `follower_id` references `users`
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
* `user_id` references `users`
* `track_id` references `tracks`
* index on `[:user_id, :track_id], unique: true`
* `belongs_to` `user`
* `belongs_to` `track`

## `station_created_from`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `station_id`    | integer       | not null, foreign key |
| `media_id`      | integer       | not null, foreign key |
| `type_id`       | integer       | not null, foreign key |
* `station_id` references `stations`
* `media_id` references `artists` or `albums` or `tracks` or `genres`
* `type_id` references `media_types`
* index on `[:station_id, :media_id, type_id], unique: true`
* `belongs_to` `station`
* `belongs_to` `media_type`
* `belongs_to` `media_instance`
