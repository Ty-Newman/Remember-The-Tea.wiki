![DB Diagram](https://github.com/Ty-Newman/Remember-The-Tea/blob/main/RememberTheTea_Schema.png?raw=true)


## `Users`

| column name       | data type | details                   |
|:-----------------:|:---------:|:-------------------------:|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |

- Users `hasMany` `Lists`


## `Lists`

| column name       | data type | details                   |
|:-----------------:|:---------:|:-------------------------:|
| `id`              | integer   | not null, primary key     |
| `listName`        | string    | not null                  |
| `userId`          | integer   | not null, foreign key     |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |

- Lists `belongsTo` `User`
- List `hasMany` `Tasks`

## `Tasks`

| column name       | data type | details                   |
|:-----------------:|:---------:|:-------------------------:|
| `id`              | integer   | not null, primary key     |
| `taskName`        | string    | not null                  |
| `listId`          | integer   | not null, foreign key     |
| `note`            | string    | not null                  |
| `dueDate`         | date      | not null                  |
| `priority`        | integer   | not null                  |
| `createdAt`       | datetime  | not null                  |

- Tasks `belongsTo` `Lists`

