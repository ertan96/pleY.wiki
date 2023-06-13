# Backend Routes

## HTML
+ `GET /` - `StaticPagesController#FrontendIndex`

### `Users`
+ `GET /api/users/:userId` - Returns the user information for a specific user
+ `POST /api/users` - Sign up

### `Session`
+ `GET /api/session` - Restore session
+ `POST /api/session` - Log in
+ `DELETE /api/session` - Log out

### `Businesses`
+ `GET /api/businesses` - Returns a list of businesses
+ `GET /api/businesses/:businessId` - Returns information about a specific business, along with the reviews
+ `POST /api/businesses` - Creates a new business
+ `PATCH /api/businesses/:businessId` - Edit information of a specific business
+ `DELETE /api/businesses/:businessId` - Deletes a specific business

### `Reviews`
+ `GET /api/businesses/:businessId/reviews` - Returns a list of reviews for a specific business
+ `POST /api/businesses/:businessId/reviews` - Creates a new review for a specific business
+ `PATCH /api/reviews/:reviewId` - Updates information of a specific review
+ `DELETE /api/reviews/:reviewId` - Deletes a specific review