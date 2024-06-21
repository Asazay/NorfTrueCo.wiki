## User Information
* A user can view all of their information
  * `GET api/users/<int: userId>/information`
* A user can edit their information
  * `PUT api/users/<int: userId>/information`

## Items
* A user may view all available items
  * ` GET api/items`
* A user may view a single item
  * `GET api/items/<int: itemId>`
* A user may view items by category
  * `GET api/items/category`
* A user may view items by gender
  * `GET api/items/gender`

## Orders
* A user can view all of their orders
  * `GET api/orders/<int: userId>`
* A user can create a order
  * `POST api/orders/<int: userId>`
* A user can edit their order
  * `PUT api/orders/<int: userId>/<int: orderId>`
* A user can cancel/delete their order
  * `DELETE api/orders/<int: userId>/<int: orderId>`
  

## Reviews
* A user may see all reviews on a item
  * `GET api/reviews/<int: itemId>`
* A user may create a review on a item
  * `POST api/reviews/<int: itemId>`
* A user may edit their review on a item
  * `PUT api/reviews/<int: itemId>/<int: reviewId>`
* A user may delete their review on a item
  * `DELETE api/reviews/<int: itemId>/<int: reviewId>`

## Favorites
* A user can view all their favorited items
  * `GET api/favorites/<int: userId>`
* A user can add a favorite item
  * `POST api/favorites/<int: userId>/<int itemId>`
* A user can remove a favorited item
  * `DELETE api/favorites/<int: userId>/<int: itemId>`
