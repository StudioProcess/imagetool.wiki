```PHP
Route::group(['prefix' => '/user'], function () {

	Route::post('/register', 'UserController@register');

	Route::post('/login', 'UserController@login');

	Route::group(['middleware' => 'jwt-auth'], function () {

		Route::post('/get_user_details', 'UserController@get_user_details');

		Route::post('/update', 'UserController@update');

		Route::get('/logout', 'UserController@logout');

		Route::get('/get_userstats', 'UserController@get_userstats');

	});

});

Route::group(['middleware' => 'jwt-auth'], function () {

	Route::post('/add_images', 'APIController@add_images');

	Route::post('/remove_image', 'APIController@remove_image');

	Route::get('/get_images', 'APIController@get_images');

	Route::post('/set_cover', 'APIController@set_cover');

	Route::get('/get_cover_settings', 'APIController@get_cover_settings');

	Route::get('/get_image_archive', 'APIController@get_image_archive');
	
});
```