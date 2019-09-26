# Users

| column name     | data type | details                   |   
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     | 
| username        | string    | not null, indexed, unique |  
| email           | string    | not null, indexed, unique | 
| password_digest | string    | not null                  | 
| session_token   | string    | not null indexed, unique  | 
| created_at      | datetime  | not null                  | 
| updated_at      | datetime  | not null                  | 

* user has many playlists
* user has many likes

# Songs

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed              |
| artist_id   | string    | not null, indexed, foreign key |
| album_id    | string    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* song belong to artist
* song belong to album
* song has many likes

# Likes

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| track_id    | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* joins table between user and track -- likes belong to user and track
* [track_id, user_id] unique: true (user can't like the same song twice)


# Artists

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name         | string    | not null, indexed     |
| bio          | text      | not null              |
| genre_id     | string    | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* artist has many songs
* artist has many albums
* artist belongs to genre
* index on genre_id

# Albums

| column name  | data type | details                       |
|--------------|-----------|-------------------------------|
| id           | integer   | not null, primary key         |
| name         | string    | not null, indexed             |
| type         | text      | not null                      |
| artist_id    | integer   | not null, foreign key, indexed|
| year         | integer   | not null                      |
| created_at   | datetime  | not null                      |
| updated_at   | datetime  | not null                      |

* albums have many songs
* album belongs to an artist

# Playlists

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| title        | string    | not null, indexed     |
| user_id      | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* [title, user_id] unique: true (user can't have the same playlist title twice)
* playlist belong to user 
* playlist has many songs
* index on user_id

# Playlist songs

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| playlist_id  | integer   | not null, indexed, foreign key |
| song_id      | integer   | not null, indexed, foreign key |
| position     | integer   | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* joins table between song and playlist -- playlist songs belong to songs and playlist
* position is the position of song in playlist
* [song_id, playlist_id] unique: true (playlist can't have the same song twice in their playlist)


# Genres

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | integer   | not null, primary key     |
| category     | string    | not null, indexed, unique |
| created_at   | datetime  | not null                  |
| updated_at   | datetime  | not null                  |

* Genres have many artists
