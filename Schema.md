# Met Sample Schema

# users
| column name | data type | details |
| ------------- |:-------------:| ------|
| id      | integer | not null, primary key|
| username      | string      |  not null, indexed, unique |
| password_digest | string      | not null |
| image_url | string | not null |
| session_token | string | not null, indexed, unique |

# spots
| column name | data type | details |
| ------------- |:-------------:| ------|
| id      | integer | not null, primary key|
| name      | string      |  not null |
| image_url | string | not null |
| latitude | float | not null |
| longitude | float | not null |
| location | string      | not null|
| type | string | not null |
| size | integer | not null |
| price | integer | not null |
| description | text | |
| owner_id | integer | not null, indexed, foreign key references to users |

# bookings 
| column name | data type | details |
| ------------- |:-------------:| ------|
| id      | integer | not null, primary key|
| begin_date | date | not null |
| end_date | date | not null |
| guests | integer | not null |
| booker_id      | integer      |  not null, indexed, foreign key references to users |
| spot_id | integer | not null, indexed, foreign key references to spots |

# reviews 
| column name | data type | details |
| ------------- |:-------------:| ------|
| id      | integer | not null, primary key|
| rating | integer | not null |
| body | text | |
| reviewer_id      | integer      |  not null, indexed, foreign key references to users |
| spot_id | integer | not null, indexed, foreign key references to spots |