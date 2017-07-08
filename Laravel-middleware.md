[Laravel middleware](https://www.tutorialspoint.com/laravel/laravel_middleware.htm)

Middleware can be created by executing the following command:

`php artisan make:middleware <middleware-name>`

(this is copy and paste from the link: https://www.tutorialspoint.com/laravel/laravel_middleware.htm)

Register Middleware
We need to register each and every middleware before using it. There are two types of Middleware in Laravel.

Global Middleware
Route Middleware
The Global Middleware will run on every HTTP request of the application, whereas the Route Middleware will be assigned to a specific route. The middleware can be registered at app/Http/Kernel.php. This file contains two properties $middleware and $routeMiddleware. $middleware property is used to register Global Middleware and $routeMiddleware property is used to register route specific middleware.

To register the global middleware, list the class at the end of $middleware property.

    protected $middleware = [
       \Illuminate\Foundation\Http\Middleware\CheckForMaintenanceMode::class,
       \App\Http\Middleware\EncryptCookies::class,
       \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
       \Illuminate\Session\Middleware\StartSession::class,
       \Illuminate\View\Middleware\ShareErrorsFromSession::class,
       \App\Http\Middleware\VerifyCsrfToken::class,
       ];

To register the route specific middleware, add the key and value to $routeMiddleware property.

    protected $routeMiddleware = [
       'auth' => \App\Http\Middleware\Authenticate::class,
       'auth.basic' => \Illuminate\Auth\Middleware\AuthenticateWithBasicAuth::class,
       'guest' => \App\Http\Middleware\RedirectIfAuthenticated::class,
    ];

***
> The only way to learn something is by doing it

    Route::get('role',function(){
       echo "Role 1 ";
    })->middleware(RoleMiddleware::class);

