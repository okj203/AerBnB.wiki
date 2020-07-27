## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of displayed spots and for the User Search feature
* GET /api/users/:user_id - user's show page (profile)
* POST /api/users - sign up

## spots
* GET /api/spots returns relevant spots (filtered by data/params)
* GET /api/spots/:id - returns spots
* POST /api/spots - creates a spot
* PATCH /api/spots/:id - edit a spot
* DELETE /api/spots/:id - remove a spot

## bookings
* GET /api/bookings - show all bookings of a user
* GET /api/bookings/:id - show a booking
* DELETE /api/bookings/:id - delete (cancel) a booking

## reviews
* GET /api/reviews - returns relevant reviews
* GET /api/reviews/:id - returns a review
* POST /api/reviews - creates a review
* PATCH /api/reviews/:id - edit a review
* DELETE /api/reviews/:id - remove a review

## session
* POST /api/session - log in
* DELETE /api/session - log out
