# HTML
* GET /StaticPagesController#root

# API Endpoints

## Users
* GET /api/users - return a user's login information
* POST /api/users - sign up user

## Sessions
* POST /api/session - login
* DELETE /api/session - logout

## Songs
* GET /api/songs - return all songs
* GET /api/songs/:id - return a song

## Artists
* GET /api/artists - return all artists
* GET /api/artists/:id - return a artist

## Albums
* GET /api/albums - return all albums
* GET /api/albums/:id - return a albums

## Playlist
* GET /api/playlists - returns all playlists
* GET /api/playlists/:id - returns playlist
* POST /api/playlists - creates a playlist
* PATCH /api/playlists/:id - update a playlist
* DELETE /api/playlists/:id - delete a playlist

## likes
* POST /api/songs/:song_id/likes - like a song
* DELETE /api/chirps/:song_id/likes - unlike a song

## Playlist_Songs
* POST /api/songs/:song_id/playlist_songs - add a song to playlist
* DELETE /api/songs/:song_id/playlist_songs -
delete a song to playlist

## Genres
* GET /api/genres - return all genres
* GET /api/artists/:artist_id/genres - return all genres associated with artists??





