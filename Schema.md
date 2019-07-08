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
`headline` | string | 
`website` | string | 
`profile_img` | string | 
`created_at` | datetime | not null 
`updated_at` | datetime | not null 


## `Products`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`publisher_id` | integer | not null, foreign key, indexed
`title` | string | not null
`header` | string | 
`description` | text | 
`link` | string | not null
`header_img` | string | 
`created_at` | datetime | not null 
`updated_at` | datetime | not null 

## `Product_Images`

| Column Name | Data Type | Details |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`product_id` | integer | not null, foreign key, indexed
`product_img` | string | not null
`created_at` | datetime | not null 
`updated_at` | datetime | not null 


## `Product_Tags`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`product_id` | integer | not null, foreign key, indexed
`tag_id` | integer | not null, foreign key, indexed
`name` | string | not null
`created_at` | datetime | not null 
`updated_at` | datetime | not null 


## `Product_Votes`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`user_id` | integer | not null, foreign key, indexed
`product_id` | integer | not null, foreign key, indexed
`created_at` | datetime | not null 
`updated_at` | datetime | not null 

## `Tags`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`name` | string | not null
`created_at` | datetime | not null 
`updated_at` | datetime | not null 


## `Product_Discussions`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`author_id` | integer | not null, foreign key, indexed
`product_id` | integer | not null, foreign key, indexed
`body` | string | not null
`parent_discussion_id` | integer | foreign key, indexed
`created_at` | datetime | not null 
`updated_at` | datetime | not null 

## `Product_Discussion_Votes`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
`id` | integer | not null, primary key, indexed, unique
`user_id` | integer | not null, foreign key, indexed
`discussion_id` | integer | not null, foreign key, indexed
`created_at` | datetime | not null 
`updated_at` | datetime | not null 





# `Associations`

## `Users`

| Association | Primary Key | Foreign Key | Class Name |
| :--- |:--- | :--- | :--- |
`has_many :products` | :id | :publisher_id | :Product 
`has_many :upvoted_products` | :id | :user_id | :ProductUpvote
`has_many :product_discussions` | :id | :author_id | :ProductDiscussion


## `Products`

| Association | Primary Key | Foreign Key | Class Name |
| :--- |:--- | :--- | :--- |
`has_many :upvotes` | :id | :product_id | :ProductVote
`has_many :upvoters through upvotes` | :id | :product_id | :User
`has_many :discussions` | :id | :product_id | :ProductDiscussion
`has_many :product_tags` | :id | :product_id | :ProductTag
`has_many :tags through product_tags` | :id | :product_id | :Tag


## `Product_Discussions`

| Association | Primary Key | Foreign Key | Class Name |
| :--- |:--- | :--- | :--- |
`has_many :subdiscussions` | :id | :parent_discussion_id | :ProductDiscussions
`has_many :upvotes` | :id | :discussion_id | :ProductDiscussionVotes
