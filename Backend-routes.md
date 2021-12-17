# Backend routes

## HTML

- `GET /` - `StaticPageController#root`

## API Endpoints

### `Users`
- `GET  /api/users/:id` - Returns a user
- `POST /api/users` - Creates a new user(on Sign Up)

### `Session`
- `POST /api/session` - Creates a new session for user(log in)
- `DELETE /api/session` - Ends session (log out)

### `Products`
- `GET /api/products` - Returns a list of all available for sale items 
- `GET /api/products/:id`- Returns a certain item

### `Carts`
- `GET /api/carts/:id` - Returns a certain cart
- `POST /api/carts` - Creates a new cart for User

### `Reviews`
- `GET /api/reviews/:id` - Returns a certain review
- `POST /api/reviews` - Creates a review for product
- `PATCH /api/reviews/:id` - Edit a review for product
- `DELETE /api/reviews/:id` - Removes a certain review
