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

### `Cart Items`
- `GET /api/cart_items` - Returns items in the cart of current user
- `POST /api/cart_items` - Adds an item to the cart of current user
- `PATCH /api/cart_items/:id` - Updates quantity of items in the cart of current user
- `DELETE /api/cart_items/:id` - Delete an item from the cart of current user 

### `Reviews`
- `POST /api/reviews` - Creates a review for product
- `PATCH /api/reviews/:id` - Edit a review for product
- `DELETE /api/reviews/:id` - Removes a certain review
