## `Components Organization`

* `Root`
  * `App`
    * `NavBar`
    * `Main Component`
      * `Proudct`
        * `Discussion`
    * `Footer`



## `Routes`

* `/` (Main entry path for both logged in and anonymous user)
  * `Splash`
* `/login` Login Page
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/products`
  * `ProductIndex`
    * `ProductIndexItem`
* `/products/:productId`
  * `ProductShow` show product detail
  * `ProductForm` Submit new product
* `/products/:productId/edit`
  * `ProductForm`
* `/products/:productId/discussion`
  * `ProductDiscussionForm`
* `/users`
  * `UserIndex`
* `/users/:userId`
  * `ProfileComponent`
    * `UserShow`
  * `UserProductComponent`
    * `ProductIndex` 
    * `ProductIndexItem`

