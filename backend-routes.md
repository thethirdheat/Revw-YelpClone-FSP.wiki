# Backend Routes
##  HTML
* `GET /` `StaticPagesController#root`

##  API Endpoints

### `users`
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `businesses`
* `GET /api/business` - returns index of businesses
* `GET /api/business/:id` - returns business page
* `POST /api/business` - creates a business
* `PATCH /api/business/:id` - edit a business
* `DELETE /api/business/:id` - remove a business

### `reviews`
* `GET /api/business/:business_id/reviews` - returns index of businesses
* `POST /api/business/:business_id/reviews`  - creates a business
* `PATCH /api/business/:business_id/reviews/:id` - edit a business
* `DELETE /api/business/:business_id/reviews/:id` - remove a business