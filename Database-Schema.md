# Postgres Database Schema

### **`users`**

| column name        | data type    | details  |
| -------------   |:-------------:  | -----:|
| id              | integer  | not null, primary key |
| username        | string   | not null, indexed, unique |
| password_digest | string   | not null |
| session_token   | string   | not null, indexed |
| wall_id         | integer   | not null, indexed, unique |
| created_at      | datetime | not null |
| updated_at      | datetime | not null |

* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `wall_id, unique: true`; foreign key on walls table

### **`comments`**

| column name        | data type    | details  |
| -------------   |:-------------:  | -----:|
| id              | integer  | not null, primary key |
| body        | body   | not null |
| post_id | integer   | not null, indexed |
| author_id | integer   | not null, indexed |
| created_at      | datetime | not null |
| updated_at      | datetime | not null |

* index on `post_id and author_id`; foreign keys on posts table and user table, respectively
* Check posts table regarding tables architecture

### **`posts`**

| column name        | data type    | details  |
| -------------   |:-------------:  | -----:|
| id              | integer  | not null, primary key |
| body        | body   | not null |
| wall_id | integer   | not null, indexed |
| author_id | integer   | not null, indexed |
| created_at      | datetime | not null |
| updated_at      | datetime | not null |

* index on `wall_id and author_id`; foreign keys on walls table and user table, respectively
* Could this be redundant and just do comments on a wall and comments on comments?

### **`walls`**

| column name        | data type    | details  |
| -------------   |:-------------:  | -----:|
| id              | integer  | not null, primary key |
| owner_id | integer   | not null, indexed, unique |
| created_at      | datetime | not null |
| updated_at      | datetime | not null |

* index on `owner_id, unique: true`
* user should only own 1 wall, wall can be posted/commented on


### **`friendships`**

| column name        | data type    | details  |
| -------------   |:-------------:  | -----:|
| id              | integer  | not null, primary key |
| user1_id        | string   | not null, indexed |
| user2_id        | string   | not null, indexed |
| created_at      | datetime | not null |
| updated_at      | datetime | not null |

* index on `user1_id and user2_id`; represents 1 friendship
* Foreign keys on the users table
