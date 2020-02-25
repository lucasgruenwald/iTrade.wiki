Schema: 

## users
|      Column     |   Type   |  Constraints  |
|:---------------:|:--------:|:-------------:|
| username        | string   | null: false   |
| password_digest | string   | null: false   |
| session_token   | string   | null: false   |
| f_name          | string   | null: false   |
| l_name          | string   | null: false   |
| current_balance | float    | null: false   |
| available_cash  | float    | null: false   |
| created_date    | datetime | null: false   |