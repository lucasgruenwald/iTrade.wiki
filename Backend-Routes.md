# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints 

### users 
* POST - /api/users - sign up 

### session 
* POST - /api/session - log in 
* DELETE - /api/session - log out 

### transactions
* GET - /api/users/:user_id/transactions - view trade history (filtered)
* POST - /api/transactions - trade stock

### holdings
* GET - api/users/:user_id/holdings - show user's portfolio 
 
### watchings
* GET - /api/users/:user_id/watchings - view watchlist (filtered)
* POST - /api/users/:user_id/watchings - add to watchlist
* DELETE - /api/watchings/:stock_ticker - remove from watchlist
 
### companies
* GET - /api/companies - show all public companies


