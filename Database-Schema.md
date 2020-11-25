### Users
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`username`| string | not null, unique|
|`email`| string| not null, unique|
|`hashedPassword` | string| not null|
|`createdAt`| datetime| not null |
|`updateAt`| datetime| not null|
* ` Users.associate = function(models) {
    const columnMapping = {
      foreignKey: 'userId',
      through: 'Lists',
      otherKey: 'tasksId',
    };
    User.belongsToMany(models.Task, columnMapping);
  };
  return Person;
};`
### Lists
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`name`| string | not null, unique|
|`tasksId`| string| not null, foreign key|
|`userId` | string| not null, foreign key|

### Tasks
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null|
|`dueDate`| date | not null|
|`name`| string| not null|
|`completed` | boolean| not null|
|`listsId` | integer| not null, foreign key|
|`duration`| integer |

### JoinedListsAndTasks
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null|
|`listId`| integer | not null, foreign key|
|`taskId`| integer| not null, foreign key|
