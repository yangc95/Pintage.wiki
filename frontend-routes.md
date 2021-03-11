## Frontend Routes

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `PinIndex`
    * `PinIndexForm`
    * `PinIndexItem`
      * `PinIndexItemDetail`
* `/users/:userId`
  * `Profile Component`
  * `BoardIndex`
    * `BoardIndexItem`
* `/pins/new`
  * `PinForm`
* `/pins/:pinId`
  * `PinShow`
* `/boards/new`
  * `BoardForm`
* `/boards/:boardId`
  * `BoardShow`
* `/follows`
  * `FollowShow`