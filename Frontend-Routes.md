Frontend Routes

The components are organized as follows:
* `Root`
  * `App`
    * `Navbar`
    * Main Component
    * `Footer`

The following routes, defined in `App`, will render components between `Navbar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `ReviewIndex`
    * `ReviewIndexItem`
* `/users/:userId`
    * `ProfileComponent`
    * `ReviewIndex`
      * `ReviewIndexItem`
* `/reviews/new`
  * `ReviewForm`
* `/reviews/:reviewId`
  * `ReviewShow`
* `/reviews/:reviewId/edit`
  * `ReviewForm`
* `/beers/new`
  * `BeerForm`
* `/beers/:beerId`
  * `BeerShow`
* `/beers/:beerId/edit`
  * `BeerForm`
