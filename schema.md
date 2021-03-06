# Postgres Database Schema

## `users`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`passsword_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `pins`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|``||not null|
|``||not null|
|``||not null|
|``||not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|


## `boards`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`title`|string|not null, unique|
|`image_url`|string|not null|
|``||not null|
|``||not null|
|``||not null|
|``||not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## `follows`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|``||not null|
|``||not null|
|``||not null|
|``||not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|