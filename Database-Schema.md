## Schema for PostgreSQL using Sequelize

`Users`
=======
| column name       | data type | details                   |
|:-----------------:|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, unique          |
| `email`           | string    | not null, unique          |
| `password`        | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |
### Constraints
- `email` has **unique**, **not null** constraint
- `username` has **unique**, **not null** constraint
- `password` has **unique** constraint
### Relationships
- `User` `hasMany` `Playlists` associations
- `User` `hasMany` `Likes` associations
- `User` `hasMany` `Uploads` associations

<hr>

`Playlists`
===========
| column name       | data type | details                               |
|:-----------------:|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `title`           | string    | not null, indexed, unique             |
| `songs`           | string    | not null                              |
| `userId`          | string    | not null, foreignKey, indexed, unique |
| `createdAt`       | datetime  | not null                              |
| `updatedAt`       | datetime  | not null                              |
### Constraints
- `title` has **unique** constraint
- `songs` has **not null**, **unique** constraint
- `title` `userId` has unique constraint from same index
### Relationships
- `Playlists` `belongsTo` `Users` associations

<hr>

`Likes`
=======
| column name       | data type | details                               |
|:-----------------:|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `url`             | string    | not null, indexed, unique             |
| `userId`          | string    | not null, foreignKey, indexed, unique |
| `createdAt`       | datetime  | not null                              |
| `updatedAt`       | datetime  | not null                              |
### Constraints
- `url` has **unique** constraint
- `userId` has **unique** constraint
### Relationships
- `Likes` `belongsTo` `Users` associations

<hr>

`Follows`
=========
| column name       | data type | details                               |
|:-----------------:|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `url`             | string    | not null, indexed, unique             |
| `userId`          | string    | not null, foreignKey, indexed, unique |
| `createdAt`       | datetime  | not null                              |
| `updatedAt`       | datetime  | not null                              |
### Constraints
- `url` has **unique** constraint
- `userId` has **unique** constraint
### Relationships
- `Follows` `belongsTo` `Users` associations

<hr>

`Uploads`
=========
| column name       | data type | details                               |
|:-----------------:|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `title`           | string    | not null, indexed, unique             |
| `userId`          | string    | not null, foreignKey, indexed, unique |
| `album`           | string    | not null, unique                      |
| `createdAt`       | datetime  | not null                              |
| `updatedAt`       | datetime  | not null                              |
### Constraints
- `title` has **not null**, **unique** constraint
- `userId` has **unique** constraint
- `album` has **unique** constraint
### Relationships
- `Uploads` `belongsTo` `Users` associations
### Indexes
- Unique [`userId`, `album`]

<hr>
