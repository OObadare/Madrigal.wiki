**users**

|Column Name| Data Type | Details |
------------|-----------|---------|
|id | integer | not null, primary key|
|username | string | not null|
|email | string | not null|
|password_digest | string | not null|
|session_token | string | not null|
|created_at | datetime | not null|
|updated_at| datetime | not null|

**playlists**

|Column Name| Data Type | Details |
------------|-----------|---------|
|id | integer | not null, primary key|
|title| string | not null|
|user_id | integer | not null|
|image_location| string | not null|
|description | string | |

* user_id references users

**tracks**

|Column Name| Data Type | Details |
------------|-----------|---------|
|id | integer | not null, primary key|
|title| string | not null|
|artist| string| not null|
|album| string| not null|

**likes**

|Column Name| Data Type | Details |
------------|-----------|---------|
|id | integer | not null, primary key|
|user_id | integer |not null|
|playlist_id | integer| not null|

* keeps track of which user liked which playlist 

**tracklist**

|Column Name| Data Type | Details |
------------|-----------|---------|
| id | integer | not null, primary key|
|playlist_id | integer | not null|
|track_id | integer | not null|