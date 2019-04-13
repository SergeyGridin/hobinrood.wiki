# Database Schema

## **Users**

| Column Name     | Data Type     | Details                   |
| --------------- |:------------- | :------------------------ |
| id              | integer       | not null, primary key     |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

* index on `username, unique: true`
* index on `email`, `unique: true`
* index on `session_token, unique: true`

## **Stocks**

| Column Name     | Data Type     | Details                   |
| --------------- |:------------- | :------------------------ |
| id              | integer       | not null, primary key     |
| name            | string        | not null                  |
| ticker          | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

* index on `ticker, unique: true`



## **Watchlists**

| Column Name     | Data Type     | Details                   |
| --------------- |:------------- | :------------------------ |
| id              | integer       | not null, primary key     |
| user_id         | integer       | not null, indexed         |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

* `user_id` references `users`
* index on `user_id, unique: true`




## **Watchlist Items**

| Column Name     | Data Type     | Details                   |
| --------------- |:------------- | :------------------------ |
| id              | integer       | not null, primary key     |
| watchlist_id    | integer       | not null, indexed, unique |
| stock_id        | integer       | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

* `watchlist_id` references `watchlists`
* `stock_id` references `stocks`
* index on `watchlist_id, unique: true`
* index on `stock_id, unique: true`


## **Transactions**

| Column Name     | Data Type     | Details                        |
| --------------- |:------------- | :----------------------------- |
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, indexed, foreign key |
| stock_id        | integer       | not null, indexed, foreign key |
| price           | float         | not null                       |
| num_shares      | integer       | not null                       |
| order_type      | string        | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* `user_id` references `users`
* `stock_id` references `stocks` 
* index on `ticker, unique: true`
* index on `user_id, unique: true`



## **Stock Holdings**

| Column Name     | Data Type     | Details                        |
| --------------- |:------------- | :----------------------------- |
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, indexed, foreign key |
| stock_id        | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* `user_id` references `users`
* `stock_id` references `stocks`
* index on `user_id, unique: true`
* index on `stock_id, unique: true`



## **Deposits**

| Column Name     | Data Type     | Details                        |
| --------------- |:------------- | :----------------------------- |
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, indexed, foreign key |
| amount          | float         | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* `user_id` references `users`
* index on `user_id, unique: true`