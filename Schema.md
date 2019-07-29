Users

|   Column Name:  | Datatype: | Details                        |
|:---------------:|-----------|--------------------------------|
|     username    | string    | null: false, add_index, unique |
|      email      | string    | null: false, add_index, unique |
|    picture_url  | string    | add_index                      |
|  session_token  | string    | null: false, add_index, unique |
| password_digest | string    | null: false                    |

Tracks

| Column Name: | Datatype: | Details                |
|:------------:|-----------|------------------------|
|  uploader_id | integer   | null: false, add_index |
|     title    | string    | null: false, add_index |
|  description | string    |                        |
|  picture_url | string    | add_index              |
|   track_url  | string    | null: false, add_index |
|  comment_id  | integer   | add_index              |
|  description | string    |                        |
|     genre    | string    |                        |
|   track_id   | integer   | null: false, add_index |

Comments

|    Column Name:   | Datatype: | Details                |
|:-----------------:|-----------|------------------------|
|     author_id     | integer   | null: false, add_index |
|        body       | string    | null: false            |
| parent_comment_id | integer   | add_index              |

Playlist

| Column Name: | Datatype: | Details                |
|:------------:|-----------|------------------------|
|  uploader_id | integer   | null: false, add_index |
|     title    | string    | null: false, add_index |
|     genre    | string    |                        |


User likes to Track

| Column Name: | Datatype: | Details                |
|:------------:|-----------|------------------------|
|    user_id   | integer   | null: false, add_index |
|   track_id   | integer   | null: false, add_index |

User Follows Playlist

| Column Name: | Datatype: | Details                |
|:------------:|-----------|------------------------|
|    user_id   | integer   | null: false, add_index |
|  playlist_id | integer   | null: false, add_index |