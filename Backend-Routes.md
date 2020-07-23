## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of displayed spots and for the User Search feature
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## spots
* GET /api/spots returns relevant spots (filtered by data/params)
* GET /api/spots/:id - returns spots
* POST /api/spots - creates a spot
* PATCH /api/spots/:id - edit a spot
* DELETE /api/spots/:id - remove a spot