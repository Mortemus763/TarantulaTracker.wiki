![image](https://github.com/user-attachments/assets/640dd288-fcce-4b2a-aa78-de22556fbd40)
Table users {
  id            int [primary key, increment]
  username      varchar(50) [unique, not null]
  email         varchar(100) [unique, not null]
  password_hash varchar(255) [not null]
  created_at    timestamp 
  updated_at    timestamp
}

Table tarantulas {
  id          int [primary key, increment]
  user_id     int [not null, ref: > users.id]
  name        varchar(100) [not null]
  species     varchar(100)
  age         int
  description text
  created_at  timestamp 
  updated_at  timestamp
}

Table forum_posts {
  id          int [primary key, increment]
  user_id     int [not null, ref: > users.id]
  title       varchar(255) [not null]
  content     text [not null]
  created_at  timestamp 
  updated_at  timestamp
}

Table forum_replies {
  id          int [primary key, increment]
  post_id     int [not null, ref: > forum_posts.id]
  user_id     int [not null, ref: > users.id]
  content     text [not null]
  created_at  timestamp 
  updated_at  timestamp
}

Table tags {
  id   int [primary key, increment]
  name varchar(50) [unique, not null]
}

Table forum_post_tags {
  id       int [primary key, increment]
  post_id  int [not null, ref: > forum_posts.id]
  tag_id   int [not null, ref: > tags.id]
}

Table favorites {
  id           int [primary key, increment]
  user_id      int [not null, ref: > users.id]
  tarantula_id int [not null, ref: > tarantulas.id]
  created_at   timestamp 
}