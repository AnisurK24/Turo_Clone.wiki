***

### Components:

* `Root`
    * `App`
        * `Navbar`
        * (Main Components)
        * `Footer`

### Main Components:

* `/`
    * `Splash`
    * `SearchForm`
* `/signup`
    * `SessionForm`
* `/login`
    * `SessionForm`
* `/users/:userId`
    * `UserShow`
* `/users/:userId/rentals`
    * `UserRentalsIndex`
        * `UserRentalIndexItem`
* `/users/:userId/cars`
    * `UserCarsIndex`
        * `UserCarIndexItem`
* `/cars`
    * `CarsIndex`
        * `CarIndexItem`
        * `Map`
* `/cars/new`
    * `CarForm`
* `/cars/:carId`
    * `CarShow`
        * `RentalForm`
* `/cars/:carId/edit`
    * `CarForm`