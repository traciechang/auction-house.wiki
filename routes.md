# Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out 

### users
* `POST /api/users` - create an account

### auctions
* `POST /api/auctions` - create an auction
* `GET /api/auctions` - returns relevant auctions
* `PATCH /api/auctions/:id` - edit auction
* `GET /api/auctions/:id` - returns an auction

### inventories
* `PATCH /api/inventories/:id` - edit inventory

### inventory_items
* `PATCH /api/inventory_items/:id` - edit inventory item

### bids
* `POST /api/bids` - create a bid
* `GET /api/bids` - return relevant bids
* `GET /api/bids/:id` - returns a bid

## Frontend Routes
* `/` - browse, homepage
* `/login`
* `/signup`
* `/profile` - user profile
* `/sell` - create an auction
* `/auctions` - shows all of current user’s auctions
* `/bids` - shows all auctions that current user has bid on

