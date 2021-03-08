# Postgres Database Schema

## `users`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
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
|`title`|string|not null|
|`about`|text||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## `boards`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`name`|string|not null, unique|
|`pin_id`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `pin_id`

## `follows`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`follower_id`|integer|not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `follower_id`