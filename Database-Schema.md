## Users

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `username`       | string        | not null, unique      |
| `email`          | string        | not null, unique      |
| `hashedPassword` | string        | not null              |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Followers` association

## Stories table

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `draft`          | text          |                       |
| `publishedStory` | text          | not null              |
| `title`          | string        | not null              |
| `userId`         | integer       | not null, foreign key |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- `userId` references `Users` table
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Comments` association

## Comments table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `commentStory`  | text          | not null              |
| `storyId`       | integer       | not null, foreign key |
| `userId`        | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `storyId` references `Stories` table
- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Comments` association
- Sequelize `belongsTo` `Stories` association

## Likes table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `likesCount`    | integer       |                       |
| `storyId`       | integer       | not null, foreign key |
| `userId`        | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `storyId` references `Stories` table
- Sequelize `belongsTo` `Stories` association
- Sequelize `belongsTo` `Comments` association

## Followers table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `userId`        | integer       | not null, foreign key |
| `followerId`    | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `followerId` references `Users` table
- Sequelize `belongsTo` `Users` association
