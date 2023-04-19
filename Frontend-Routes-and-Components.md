* `/`
  * `Home` with car/city search categories and Caro info
  * `SearchBarComponent` with location, dates, times
  * `UserProfileLinkComponent` with profile pic if logged in, placeholder image if logged out, link to profile and logout
* `/login`
  * `SessionForm` modal
* `/signup`
  * `SessionForm` modal
* `/cars`
  * `SearchBarComponent`
  * `CarIndex` based on query string in URL
    * `CarIndexItem`
  * `GoogleMapsComponent`
  * `FilterComponent` with all car features listed in `car_features`
  * `UserProfileLinkComponent`
* `/users/:userId`
  * `ProfileComponent`
  * `TripsIndex` based on user ID
    * `TripIndexItem`
  * `FavoritesIndex` based on user ID
    * `FavoritesIndexItem`
  * `UserProfileLinkComponent`
  * `SearchBarComponentMini` with location only
* `/cars/:carId`
  * `CarShowComponent`
  * `HostComponent` with host name, badges, trips, pic, join date
  * `FeaturesIndex` based on car ID
    * `FeaturesIndexItem`
  * `RatingIndex` based on car ID
    * `RatingIndexItem`
  * `GoogleMapsComponent`
  * `BookingTimeComponent` with date/time ranges pulling from prior search, but editable
  * `UserProfileLinkComponent`
  * `SearchBarComponentMini`
  * `TripFormLinkComponent` to route to trips booking form
  * `FavoriteForm` for one-click favoriting and unfavoriting car
* `/trips/new`
  * `BookingTimeComponent`
  * `CarIndexItem`
  * `TripForm`
    * `ExtrasComponent` listing available trip extras which are same for all trips
  * `UserProfileLinkComponent`
  * `SearchBarComponentMini`
* `/trips/:tripId`
  * `TripShowComponent`
  * `HostComponent` with host name, badges, trips, pic, join date
  * `ExtrasIndex` based on trip ID
    * `ExtrasIndexItem`
  * `UserProfileLinkComponent`
  * `SearchBarComponentMini`
  * `CarIndexItem`
  * `TripDelete` button to delete trip
* `/trips/:tripId/edit`
  * `BookingTimeComponent`
  * `CarIndexItem`
  * `TripForm`
    * `ExtrasComponent` listing available trip extras which are same for all trips
  * `UserProfileLinkComponent`
  * `SearchBarComponentMini`
  * `TripDelete`