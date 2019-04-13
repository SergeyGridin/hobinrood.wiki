# Backend Routes

## HTML

* `GET /` `StaticPagesController`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns user information for the account state
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `stocks`
* `GET /api/stocks` - returns relevant stocks filtered by `data/params`
* `GET /api/stocks/:ticker` - returns a stock
### `transactions`
* `GET /api/transactions` - returns all the transaction for the current user
* `POST /api/transactions` - creates a transaction
### `watchlists`
* `GET /api/watchlists` - returns watchlist for the user
* `POST /api/watchlists` - adds stock to user's watchlist
* `DELETE /api/watchlists/:id` - removes stock from user's watchlist


