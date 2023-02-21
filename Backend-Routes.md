# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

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

