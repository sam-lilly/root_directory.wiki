
column name	data type	details
id	integer	not null, primary key
email	string	not null, unique
password_digest	string	not null
session_token	string	not null, unique
fname	string	not null
lname	string	not null
phone_num	string	
address	string	
city_id	integer	not null, indexed, foreign key
created_at	datetime	not null
updated_at	datetime	not null
index on email, unique: true
index on session_token, unique: true
game_places