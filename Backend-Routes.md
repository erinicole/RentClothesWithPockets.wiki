# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/clothing` - returns all clothing products 

### `reviews`
+ `GET /api/user/reviews` - returns relevant reviews (filtered by `data`/`params`)
+ `GET /api/user/reviews/:id` - returns a review
+ `POST /api/user/reviews` - creates a review
+ `PATCH /api/user/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `wishlist`
+ `GET /api/user/lists` - returns relevant lists (filtered by `data`/`params`)
+ `GET /api/user/list/:id` - returns a list
+ `POST /api/user/list` - creates a list
+ `PATCH /api/user/list/:id` - edit a list
+ `DELETE /api/list/:id` - remove a list

### `likes`
+ `POST /api/clothing/:product_id/likes` - like an item
+ `DELETE /api/chirps/:product_id/likes` - unlike a chirp

Note: likes does not include a `GET` route because we will have these routes render the inside of the products?
