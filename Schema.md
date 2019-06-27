Welcome to the aA-final-project wiki!

Table & Schema


`Users` 

| Column Name | Data Type | Details  |
| :------------- |:-------------| :-----|
username | string | not null, indexed, unique 
password_digest | string | not null, indexed, unique 
session_token | string | not null, indexed, unique 
email | string | not null, unique 
created_at | datetime | not null 


`Products`

| Column Name | Data Type | Details  |
| :--- |:--- | :--- |
username | string | not null, indexed, unique 
password_digest | string | not null, indexed, unique 
session_token | string | not null, indexed, unique 
email | string | not null, unique 
created_at | datetime | not null 