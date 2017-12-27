|Column Name	|Data Type|	Details|
|-|-|-|
|id|	integer	|not null, primary key|
email	string	not null, indexed, unique
username	string	not null, indexed
img_url	string	
password_digest	string	not null
session_token	string	not null, indexed
created_at	datetime	not null
updated_at	datetime	not null

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |