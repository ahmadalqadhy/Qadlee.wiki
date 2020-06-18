Our components are organized as follows:

* `Root`
  * `App`
     * All other components

The following routes, defined in App will render as dictated by the url path.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/dashboard`
  * `Navbar`
  * `PostForm`
  * `PostIndex`
    * `PostIndexItem`
* `/users/:userId`
  * `Navbar`
  * `UserBio`
  * `PostIndex`
    * `PostIndexItem`
* `/explore/:type`
  * `Navbar`
  * `ExploreNavbar`
  * `PostIndex`
    * `PostIndexItem`

OR (to verify with PA)

* `/trending`
  * `Navbar`
  * `ExploreNavbar`
  * `PostIndex`
    * `PostIndexItem`
* `/text`
  * `Navbar`
  * `ExploreNavbar`
  * `PostIndex`
    * `PostIndexItem`
* `/photos`
  * `Navbar`
  * `ExploreNavbar`
  * `PostIndex`
    * `PostIndexItem`
* `/gifs`
  * `Navbar`
  * `ExploreNavbar`
  * `PostIndex`
    * `PostIndexItem`