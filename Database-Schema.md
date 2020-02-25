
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
        has many: holdings
        has many: watchings
        has many: activities


## holdings
| ﻿Column        | Type    | Constraints           |
|---------------|---------|-----------------------|
| id            | integer | not null, primary key |
| user_id       | integer | not null, foreign key |
| stock_ticker  | string  | not null, foreign key |
| share_count   | float   | not null              |
| crypto        | boolean | not null              |
        belongs to: user
        belongs to: company


## watchings 
| ﻿Column        | Type    | Constraints           |
|---------------|---------|-----------------------|
| id            | integer | not null, primary key |
| user_id       | integer | not null, foreign key |
| stock_ticker  | string  | not null, foreign key |
| crypto        | boolean | not null              |
        belongs to: user
        belongs to: company 


## companies
| ﻿Column         | Type    | Constraints           |
|----------------|---------|-----------------------|
| id             | integer | not null, primary key |
| stock_ticker   | string  | not null              |
| name           | string  | not null              |
| current_price  | float   | not null              |
| last_day_price | float   | not null              |
        has many: holdings
        has many: watchings
        has many: activities


## activities
| ﻿column           | Type     | Constraints           |
|------------------|----------|-----------------------|
| id               | integer  | not null, primary key |
| user_id          | integer  | not null, foreign key |
| stock_ticker     | string   | not null, foreign key |
| purchase         | boolean  | not null              |
| num_shares       | float    | not null              |
| average_price    | float    | not null              |
| transaction_date | datetime | not null              |
        belongs to :user
        belongs to :company
