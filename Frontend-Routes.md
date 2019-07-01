Frontend Routes

The components are organized as follows:
* Root
  * App
    * Navbar
    * Main Component
    * Footer

The following routes, defined in App, will render components between Navbar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /feed
  * ReviewIndex
    * ReviewIndexItem
* /users/:userId
    * ProfileComponent