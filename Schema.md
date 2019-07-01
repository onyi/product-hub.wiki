Welcome to the aA-final-project wiki!

Table & Schema


`Users` 

| Column Name | Data Type | Details  |
| :------------- |:-------------| :-----|
username | string | not null, indexed, unique 
password_digest | string | not null, indexed, unique 
session_token | string | not null, indexed, unique 
email | string | not null, unique 
headling | string | 
profile_img | string | 
created_at | datetime | not null 
updated_at | datetime | not null 

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

`Products`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
title | string | not null
header | string | not null
description | text | 
link | string | not null
user_id | integer | not null
created_at | datetime | not null 
updated_at | datetime | not null 
* index on user_id


`ProductComments`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
user_id | integer | not null
product_id | integer | not null
body | string | not null
parent_comment_id | integer | 
created_at | datetime | not null 
updated_at | datetime | not null 
* index on user_id, product_id

`ProductTags`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
product_id | integer | not null
tag_id | integer | not null
name | string | not null
created_at | datetime | not null 
updated_at | datetime | not null 
* index on product_id, tag_id


`ProductUpvotes`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
user_id | integer | not null
product_id | integer | not null
created_at | datetime | not null 
updated_at | datetime | not null 
* index on user_id, product_id

`Tags`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
name | string | not null
created_at | datetime | not null 
updated_at | datetime | not null 