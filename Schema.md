Welcome to the aA-final-project Schema wiki!

Table & Schema


## `Users` 

| Column Name | Data Type | Details  |
| :------------- |:-------------| :-----|
`id` | integer | not null, primary key, indexed, unique
`username` | string | not null, indexed, unique 
`password_digest` | string | not null 
`session_token` | string | not null, indexed, unique 
`email` | string | not null, unique 
`heading` | string | 
`profile_img` | string | 
`created_at` | datetime | not null 
`updated_at` | datetime | not null 


## `Products`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`title` | string | not null
`header` | string | not null
`description` | text | 
`link` | string | not null
`publisher_id` | integer | not null
`created_at` | datetime | not null 
`updated_at` | datetime | not null 

## `ProductTags`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`product_id` | integer | not null
`tag_id` | integer | not null
`name` | string | not null
`created_at` | datetime | not null 
`updated_at` | datetime | not null 


## `ProductUpvotes`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`user_id` | integer | not null
`product_id` | integer | not null
`created_at` | datetime | not null 
`updated_at` | datetime | not null 

## `Tags`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`name` | string | not null
`created_at` | datetime | not null 
`updated_at` | datetime | not null 


## `ProductDiscussions`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`user_id` | integer | not null
`product_id` | integer | not null
`body` | string | not null
`parent_discussion_id` | integer | 
`created_at` | datetime | not null 
`updated_at` | datetime | not null 

## `ProductDiscussionUpvotes`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`user_id` | integer | not null
`discussion_id` | integer | not null
`created_at` | datetime | not null 
`updated_at` | datetime | not null 





# `Associations`

## `Users`

| Association | Primary Key | Foreign Key | Class Name |
| :--- |:--- | :--- | :--- |
`has_many :products` | :id | :product_id | :Product 
`has_many :upvoted_product` | :id | :user_id | :ProductUpvote

