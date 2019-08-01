## HTML
* `GET` | StaticPagesController#root

## API Endpoints

### USERS
* `POST` UsersController#create **/api/users** — for storing new user signup
* `GET` UsersController#show **/api/users/:userId** | returns the user's information, including rated/reviewed bottles

### SESSION
* `POST` SessionController#create **/api/session** | logs in a user
* `DELETE` SessionController#destroy **/api/session** | logs out a user

### DISTILLERIES
* `GET` DistilleriesController#index **/api/distilleries/** | retrieves all distilleries and related info
* `GET` DistilleriesController#show **/api/distilleries/:distId** | retrieves distillery info, including all its bottle ids

### BOTTLES
* `GET` BottlesController#index **/api/bottles** | retrieves all bottles 
* `GET` BottlesController#show **/api/bottles/:bottleId** | retrieves one bottle
* `POST` BottlesController#create **/api/bottles/:bottleId** | creates a bottle
* `PATCH` BottlesController#update **/api/bottles/:bottleId** | updates a bottle (if current user created it)
* `DELETE` BottlesController#destroy **/api/bottles/:bottleId** | deletes a bottle (if current user created it)

### REVIEWS
* `GET` ReviewsController#index **/api/:userId/ratings** | gets all ratings for a bottle
* `GET` ReviewsController#index **/api/bottles/:bottleId/ratings** | gets all ratings for a bottle
* `POST` ReviewsController#create **/api/bottles/:bottleId/ratings** | creates a rating for a bottle
* `PATCH` ReviewsController#update **/api/bottles/:bottleId/ratings** | updates a rating for a bottle
* `DELETE` ReviewsController#destroy **/api/bottles/:bottleId/ratings** | updates a rating for a bottle

### REGIONS
(regions are all be predefined - users cannot add regions)
* `GET` RegionsController#index **/api/regions/:id** | retrieves all the bottle ids in a region