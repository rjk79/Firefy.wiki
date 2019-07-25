## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## songs

| column name | data type |                        details |
|-------------|-----------|--------------------------------|
| id          |  integer  | not null, primary key          |
| title       |   string  | not null                       |
| album_id    |  integer  | not null, indexed, foreign key |
| url         | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## albums

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          |  integer  | not null, primary key          |
| name        |   string  | not null                       |
| artist_id   |  integer  | not null, indexed, foreign key |
| url         | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## artists

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          |  integer  | not null, primary key |
| name        |   string  | not null              |
| url         | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## playlists

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| name        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## playlistings

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| song_id     | integer   | not null, indexed, foreign key |
| playlist_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## follows

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| playlist_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## friendships

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user1_id     | integer   | not null, indexed, foreign key |
| user2_id     | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |