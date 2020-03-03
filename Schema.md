# Database Schema:

## users
|      Column     |   Type   | Details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| first_name      | string   | not null                  |
| last_name       | string   | not null                  |
| current_balance | float    | not null                  |
| available_cash  | float    | not null                  |
| created_date    | datetime | not null                  |
        index on email, unique: true
        index on session_token, unique: true
  

## holdings
| ﻿Column        | Type    | Details               |
|---------------|---------|-----------------------|
| id            | integer | not null, primary key |
| user_id       | integer | not null, foreign key |
| stock_ticker  | string  | not null, foreign key |
| share_count   | integer | not null              |
        user_id references users
        stock_ticker references companies


## watchings 
| ﻿Column        | Type    | Details               |
|---------------|---------|-----------------------|
| id            | integer | not null, primary key |
| user_id       | integer | not null, foreign key |
| stock_ticker  | string  | not null, foreign key |
        user_id references users
        stock_ticker references companies


## activities
| ﻿column           | Type     | Details               |
|------------------|----------|-----------------------|
| id               | integer  | not null, primary key |
| user_id          | integer  | not null, foreign key |
| stock_ticker     | string   | not null, foreign key |
| purchase         | boolean  | not null              |
| num_shares       | integer  | not null              |
| average_price    | float    | not null              |
| transaction_date | datetime | not null              |
        user_id references users
        stock_ticker references companies


## companies
| ﻿Column         | Type    | Details                       |
|----------------|---------|-------------------------------|
| stock_ticker   | string  | not null, unique, primary key |
| name           | string  | not null                      |
| current_price  | float   | not null                      |
| last_day_price | float   | not null                      |
  
