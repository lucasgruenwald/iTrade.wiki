Rough Schema: 

## users
|      Column     |   Type   |    Constraints            |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| email           | string   | not null, unique          |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| f_name          | string   | not null                  |
| l_name          | string   | not null                  |
| current_balance | float    | not null                  |
| available_cash  | float    | not null                  |
| created_date    | datetime | not null                  |


## holdings
| ﻿Column        | Type    | Constraints           |
|---------------|---------|-----------------------|
| id            | integer | not null, primary key |
| user_id       | integer | not null              |
| stock_ticker  | string  | not null              |
| share_count   | float   | not null              |
| crypto        | boolean | not null              |


## watchings 
| ﻿Column        | Type    | Constraints           |
|---------------|---------|-----------------------|
|               |         |                       |
|               |         |                       |
|               |         |                       |


## companies
| ﻿Column        | Type    | Constraints           |
|---------------|---------|-----------------------|
|               |         |                       |
|               |         |                       |
|               |         |                       |


## activities
| ﻿Column        | Type    | Constraints           |
|---------------|---------|-----------------------|
|               |         |                       |
|               |         |                       |
|               |         |                       |
