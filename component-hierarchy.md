# Met Component Hierarchy with Wireframes

## General
+ Root
  + App
    + NavBar
    + MainPage
    + Footer

## NavBar
+ NavBar
  + Components:
    + SessionButtonsContainer + SessionButtons
      + State: session

## Session
+ SessionFormContainer + SessionForm
  + Route: /#/login and /#/signup
  + State: errors.login
![](https://raw.githubusercontent.com/doahuang/Met/master/design/session.png)
## Search
+ SearchIndexContainer + SearchIndex
  + Route: /#/
  + State: ui
  + Components:
    + SearchIndexItem
    + State: none (will be made with separate ajax)
![](https://raw.githubusercontent.com/doahuang/Met/master/design/search.png)
## Spots
+ SpotIndexContainer + SpotIndex
  + Route: /#/
  + State: spots
  + Components:
    + SpotIndexItem
    + State: spots[:id]
![](https://raw.githubusercontent.com/doahuang/Met/master/design/spots.png)
+ SpotShowContainer + SpotShow
  + Route: /#/spots/:spotId
  + State: spots[:id]
![](https://raw.githubusercontent.com/doahuang/Met/master/design/spot_booking_review.png)
## Reviews
+ ReviewIndexContainer + ReviewIndex
  + Route: /#/spots/:spotId
  + State: reviews
  + Components:
    + ReviewIndexItem
    + State: reviews[:id]

## Bookings
+ BookingIndexContainer + BookingIndex
  + Route: /#/bookings
  + State: bookings
  + Components:
    + BookingIndexItem
    + State: bookings[:id]
![](https://raw.githubusercontent.com/doahuang/Met/master/design/bookings.png)