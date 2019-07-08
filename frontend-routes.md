#Frontend Routes
The components will be:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`
The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Hero`
* `/login`

  * `SessionForm`
* `/signup`
  * `SessionForm`

* `/business`
  * `BusinessIndex`
    * `BusinessIndexItem`
* `/business/new`
  * `BusinessForm`

* `/business/:businessId/edit`
  * `BusinessEditForm`

* `/business/:businessId`
  * `BusinessComponent`
  * `ReviewsIndex`
    * `ReviewIndexItem`

* `/business/:businessId/reviews/`
  * `ReviewForm`
* `/business/:businessId/reviews/:reviewId/edit`
  * `ReviewEditForm` 