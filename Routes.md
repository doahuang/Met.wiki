# Met Routes

## Frontend Routes
+ `/` - homepage
+ `/login`
+ `/signup`
+ `/spots` - spot index, homepage
+ `/spots?` - spots search
+ `/spots/new` - create a spot
+ `/spots/:spotId` - spot show
+ `/spots/:spotId/edit` - update a spot
+ `/bookings` - booking show (by current user)

## HTML
+ `GET / StaticPagesController#root`

## API Endpoints
## users
+ `POST /api/users` - sign up

## session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

## spots
+ `GET /api/spots` - returns relevant spots (filtered by data/params)
+ `GET /api/spots/:id` - returns spot
+ `POST /api/spots` - creates a spot
+ `PATCH /api/spots/:id` - update a spot

## bookings
+ `GET /api/bookings` - returns relevant bookings (by current user)
+ `POST /api/spots/:spot_id/bookings` - creates a booking
+ `DELETE /api/bookings/:id` - remove a booking

## reviews
+ `POST /api/spots/:spot_id/reviews` - post a review
+ `DELETE /api/reviews/:id` - remove a review