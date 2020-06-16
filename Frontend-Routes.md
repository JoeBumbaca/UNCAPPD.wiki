Frontend Routes

The components are organized as follows:
* `Root`
  * `App`
    * `Navbar`
    * Main Component

The following routes, defined will be defined in `App`.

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
