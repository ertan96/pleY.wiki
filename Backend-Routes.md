# Backend Routes

## HTML
+ `GET /` - `StaticPagesController#FrontendIndex`

### `Users`
+ `GET /api/users/:id` - Returns the user information for a specific user
+ `POST /api/users` - Sign up

### `Session`
+ `GET /api/session` - Restore session
+ `POST /api/session` - Log in
+ `DELETE /api/session` - Log out

### `Businesses`
+ `GET /api/businesses` - Returns a list of businesses
+ `GET /api/businesses/:id` - Returns information about a specific business, along with the reviews
+ `POST /api/businesses` - Creates a new business
+ `PATCH /api/businesses/:id` - Edit information of a specific business
+ `DELETE /api/businesses/:id` - Deletes a specific business

### `Reviews`
+ `GET /api/reviews` - Returns a list of reviews for a specific business
+ `POST /api/reviews` - Creates a new review for a specific business
+ `PATCH /api/reviews/:id` - Updates information of a specific review
+ `DELETE /api/reviews/:id` - Deletes a specific review