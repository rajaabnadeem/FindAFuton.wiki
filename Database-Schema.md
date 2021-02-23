### Schema for PostgresQL using Sequelize

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` association with `Spots`
- Sequelize `hasMany` association with `Reviews`

## `Spots`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `spotId`             | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `hostId`             | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `hostId` references `Users` table
- index on `hostId` 
- Sequelize `belongsTo` association with `Users` 
- Sequelize `hasMany` association with `Reviews`

## `Reviews`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `reviewId`        | integer   | not null, primary key          |
| `body`            | string    | not null                       |
| `rating`          | integer   | not null                       |
| `authorId`        | string    | not null, indexed, foreign key |
| `spotId`          | string    | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `authorId` references `Users` table
- `spotId` references `Spots` table
- Sequelize `belongsTo` association with `Spots`
- Sequelize `belongsTo` association with `Users`

