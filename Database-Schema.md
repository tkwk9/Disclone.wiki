users		
		
Column Name	Data Type	Details
id	integer	not null, primary key
email	string	not null, indexed, unique
username	string	not null, indexed
img_url	string	
password_digest	string	not null
session_token	string	not null, indexed
created_at	datetime	not null
updated_at	datetime	not null
		
servers		
		
Column Name	Data Type	Details
id	integer	not null, primary key
name	string	not null
img_url	string	
created_at	datetime	not null
updated_at	datetime	not null
		
server_memberships		
		
Column Name	Data Type	Details
id	integer	not null, primary key
server_id	integer	not null, indexed
user_id	integer	not null, indexed
created_at	datetime	not null
updated_at	datetime	not null
		
friendships		
		
Column Name	Data Type	Details
id	integer	not null, primary key
friend_1_id	integer	not null, indexed
friend_2_id	integer	not null
created_at	datetime	not null
updated_at	datetime	not null