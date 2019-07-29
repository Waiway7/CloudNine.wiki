users
* GET /api/users - returns the user's information for displaying author's tracks/playlist and profile

session
* POST /api/session - log in
* DELETE /api/session - log out

tracks
* GET /api/tracks - returns the relevant tracks
* GET /api/tracks/:id - returns the relevant track
* POST /api/tracks - creates a new track
* PATCH /api/tracks/:id - edit a track
* DELETE /api/tracks/:id - removes a track

playlist
* GET /api/playlists - shows all playlist of user
* GET /api/playlists/:id - show a playlist 
* POST /api/playlists - create a playlist
* PATCH /api/playlists/:id - edit a playlist
* DELETE /api/playlists/:id - delete a playlist

comments
* GET /api/comments - display all comments
* POST /api/comments - create a comment
* PATCH /api/comments/:id - edit a comment
* DELETE /api/comments/:id - delete a comment

follows
* GET /api/follows/:id - show a follower
* GET /api/follows - gets all follower