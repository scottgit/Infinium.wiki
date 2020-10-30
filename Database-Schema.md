## Users table

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `username`       | string(50)    | not null, unique      |
| `email`          | string(50)    | not null, unique      |
| `hashedPassword` | binary string | not null              |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Stories` association
- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Comments` association
- Sequelize `belongsToMany` `Users` associations through `Followers`; NOTE: `foreignKey` should point to the `id` of the perspective of the `User` _being examined for the relationship_, so 

   1\. for _following_ someone else, "I" (my `id`) is the `foreignKey` and in that relation is in the `followerId` position on the `Followers` table, while who I am following is the `otherKey` set to that other user's `userId`, then

   2\. for who is a _follower_ of "me" (my `id`), again, is the `foreignKey` and in that relation is in the `userId` position on the `Followers` table, while who is my follower is the `otherKey` and has their `id` in the `followerId` position of the table. Here is the example layout of that relation:
  ```
  Users.belongsToMany(models.Users, {through: Followers, as: "following", foreignKey: "followerId", otherKey: "userId"});
  Users.belongsToMany(models.Users, {through: Followers, as: "followers", foreignKey: "userId", otherKey: "followerId"});
  ```


## Stories table

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `draft`          | text          |(null after published) |
| `publishedStory` | text          |(null until published) |
| `title`          | string(100)   | not null              |
| `subtitle`       | string(100)   |                       |
| `userId`         | integer       | not null, foreign key |
| `publishAfter`   | datetime      |                       |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- `userId` references `Users` table
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Comments` association

## Story Comments table 
**TODO**: Decide on future expansion; only need "Story" in table name if we plan to implement comments on comments
**QUESTION**: Do we want to make comments an unlimited `text` field, or rather a `string` with a reasonably high limit (255 or 510)?

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `comment`       | text          | not null              |
| `storyId`       | integer       | not null, foreign key |
| `userId`        | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `storyId` references `Stories` table
- Sequelize `hasMany` `Likes` association (**QUESTION**: I know Dale had this association, but my question is: Do we want to do likes on comments or just stories? Maybe bonus? (and would be a different Likes table I believe)
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Stories` association

## Story Likes table
**TODO**: Decide on future expansion; only need "Story" in table name if we plan to implement likes on comments

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `likesCount`    | integer       | min=0, max=50         |
| `storyId`       | integer       | not null, foreign key |
| `userId`        | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `storyId` references `Stories` table
- Sequelize `belongsTo` `Stories` association
- Sequelize `belongsTo` `Users` association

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
- Sequelize: As a join table, this actually has no associations itself, but uses associations for the table(s) involved (so in this case Users only, see code posted in users)
