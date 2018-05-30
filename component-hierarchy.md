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

## Search
+ SearchIndexContainer + SearchIndex
  + Route: /#/
  + State: ui
  + Components:
    + SearchIndexItem
    + State: none (will be made with separate ajax)

## Spots
+ SpotIndexContainer + SpotIndex
  + Route: /#/dashboard
  + State: spots
  + Components:
    + SpotIndexItem
    + State: spots[:id]

+ SpotShowContainer + SpotShow
  + Route: /#/spots/:spotId
  + State: spots[:id]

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