# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the current user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `wines`
+ `GET /api/wines` - returns list of wines
+ `GET /api/wines/:id` - returns a wine information

### `ratings`
+ `GET /api/ratings` - returns relevant ratings (filtered by `data`/`params`)
+ `GET /api/ratings/:id` - returns rating
+ `POST /api/ratings` - creates a rating
+ `PATCH /api/ratings/:id` - edit a rating
+ `DELETE /api/ratings/:id` - remove a rating

### `cart_wines`
+ `GET /api/cart_wines` - returns current user's cart items
+ `POST /api/cart_wines` - adds item to the cart
+ `PATCH /api/cart_wines/:id` - edit a item
+ `DELETE /api/cart_wines/:id` - remove a item

### `wishlists`
+ `POST /api/wishlists` - add a wine
+ `DELETE /api/wishlists/:id` - remove a wine

