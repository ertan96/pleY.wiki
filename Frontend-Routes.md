# Frontend Routes

+ `/`
  * `Splash` - Homepage
+ `/login`
  * `SessionForm` - Login page for users to login
+ `/signup`
  * `SessionForm` - Users can create new account
+ `/users/:userId`
  * `UserShow` - User show page with all their reviews
+ `/businesses/new`
  * `BusinessForm` - User can add a new business
+ `/businesses/:businessId`
  * `BusinessShow` - Business show page with business info, google maps, reviews, ratings, users can create reviews/ratings
+ `/businesses/:businessId/reviews/new`
  * `ReviewForm` - User can add a new review/rating for a business
+ `/reviews/:reviewId/edit`
  * `ReviewForm` - User can edit an existing review/rating
+ `/search`
  * `SearchResults` - Results of search query with filtering options and google maps