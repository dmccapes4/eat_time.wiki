## HTML

`GET / StaticPagesController#root`

## API Endpoints

### **`users`**

`GET api/users/:id` - returns a user

`POST api/users` - sign up

### **`session`**

`POST api/session` - log in

`DELETE api/session` - log out

### **`restaurants`**

`GET api/restaurants` - returns all restaurants to be filtered by search params

`GET api/restaurants/:id` - returns a restaurant

`POST api/restaurants` - creates a restaurant

`PATCH api/restaurants/:id` - updates a restaurant

`DELETE api/restaurants/:id` - removes a restaurant

### **`reservations`**

`GET api/reservations` - returns all reservation

`GET api/reservations/:id` - returns a reservation

`POST api/reservations` - creates a reservation

`PATCH api/reservations/:id` - updates a reservation

`DELETE api/reservations/:id` - removes a reservation

### **`reviews`**

`GET api/reviews` - returns all reviews

`GET api/reviews/:id` - returns a review

`POST api/reviews` - creates a review

`PATCH api/reviews/:id` - updates a review

`DELETE api/reviews/:id` - removes a review

### **`favorites`**

`GET api/favorites` - returns all favorites

`GET api/favorites/:id` - returns a favorite

`POST api/favorites` - creates a favorite

`DELETE api/favorites/:id` - removes a favorite

## Front End Routes

`/splash` - the splash page which scrolls down to the home page

`/home` - this page facilitates all of the reservation search/creation

`/profile` - where users can view their past and upcoming reservations as well as manage favorites
