# Authentication

##### `POST /login` Login a user
* Parameters (Body)
  * `email`
  * `password`
* Response (200)
  * `data`
    * `id`
    * `name`
    * `email`
    * `brands`
    * `theme_color`

##### `GET /logout` **Logout the user**
* Parameters
  * _none_
* Response (200)
  * _empty_

# Admin

`POST /admin/user`

`PATCH /admin/user`

`DELETE /admin/user`

`GET /admin/user_list`

`GET /admin/user_stats`

# User Session

`GET /session/userdata`

`GET /session/reset`

`POST /session/images`

`GET /session/images`

`DELETE /session/images`

`POST /session/cover`

`GET /session/cover`

`GET /session/archive`