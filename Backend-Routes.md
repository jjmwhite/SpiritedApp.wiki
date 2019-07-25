## HTML
* `GET` | StaticPagesController#root

## API Endpoints

### USERS
* `POST` UsersController#create **/api/users** — for storing new user signup
* `GET` UsersController#show **/api/users/:id** | returns the user's information, including rated/reviewed bottles

### SESSION
* `POST` SessionController#create **/api/session** | logs in a user
* `DELETE` SessionController#destroy **/api/session** | logs out a user

### DISTILLERIES
* `GET` DistilleriesController#show **/api/distilleries/:id** | retrieves distillery info, including all its bottle ids

### BOTTLES
* `GET` BottlesController#index **/api/bottles** | retrieves all bottles 
* `GET` BottlesController#show **/api/bottles/:id** | retrieves one bottle
* `POST` BottlesController#create **/api/bottles/:id** | creates a bottle
* `PATCH` BottlesController#update **/api/bottles/:id** | updates a bottle
* `DELETE` BottlesController#destroy **/api/bottles/:id** | deletes a bottle (only if current user created it)

### REVIEWS
* `GET` ReviewsController#index **/api/bottles/:bottle_id/ratings** | gets all ratings for a bottle
* `POST` ReviewsController#create **/api/bottles/:bottle_id/ratings** | creates a rating for a bottle
* `PATCH` ReviewsController#update **/api/bottles/:bottle_id/ratings** | updates a rating for a bottle
* `DELETE` ReviewsController#destroy **/api/bottles/:bottle_id/ratings** | updates a rating for a bottle

### REGIONS
(regions are all be predefined - users cannot add regions)
* `GET` RegionsController#index **/api/regions/:id** | retrieves all the bottle ids in a region