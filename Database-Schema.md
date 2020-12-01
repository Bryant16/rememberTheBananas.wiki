### Users
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`username`| string | not null, unique|
|`email`| string| not null, unique|
|`hashedPassword` | string| not null|
|`salt` | string| not null|
|`createdAt`| datetime| not null |
|`updatedAt`| datetime| not null|

*  `Users` hasMany `Lists`
*  add salt??
### Lists
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`name`| string | not null, unique|
|`userId` | string| not null, foreign key|
|`createdAt`| datetime| not null |
|`updatedAt`| datetime| not null|

*  `taskId` references `Tasks`
*  `userId` references `Users`
*  `Lists` belongsToMany `Tasks`

### Tasks
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null|
|`dueDate`| date | not null|
|`name`| string| not null|
|`completed` | boolean| not null|
|`duration`| integer |
|`reoccuring`| boolean |
|`interval`| enum |
|`softDelete`| boolean |
|`createdAt`| datetime| not null |
|`updatedAt`| datetime| not null|

*  `listId` references `Lists`
*  `Tasks` belongsToMany 'Lists`

### JoinedListsAndTasks
|column name| data type | details|
-------|----------|--------
|`name` | integer | not null|
|`listId`| integer | not null, foreign key|
|`taskId`| integer| not null, foreign key|

* `listId` references `Lists`
* `taskId` references `Tasks`