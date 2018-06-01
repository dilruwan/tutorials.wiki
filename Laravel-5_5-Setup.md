### Prerequisites
    Check ubuntu version 16.04
    Php version 7.0
    Mysql version 5.7
        login username password
    PhpMyadmin http://localhost/phpmyadmin/
    Editor - sublime 
        https://www.sublimetext.com/3 download & install
        https://www.omgubuntu.co.uk/2017/05/how-to-install-sublime-text-ubuntu-linux
    Browser Version 
        Chrome 65.0.3325.181 (Official Build) (64-bit)
        Install
        via http://askubuntu.com/questions/510056/how-to-install-google-chrome

        wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add - 
        sudo sh -c 'echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'
        sudo apt-get update 
        sudo apt-get install google-chrome-stable

        # Update
        sudo apt-get --only-upgrade install google-chrome-stable
    Advanced Rest Client

References
    https://laravel.com/docs/5.5

### Notice Board Project

    OS: Ubuntu 16.04.1
    Mysql Server: 5.7.22-0ubuntu0.16.04.1 (Ubuntu)
    Laravel: 5.5

Download composer.phar (Composer local setup)
If composer install locally no need this step 

    self update 
    php composer.phar self-update
    sudo -H composer self-update

Creating the Laravel app

    php composer.phar create-project laravel/laravel server --prefer-dist
    php composer.phar create-project laravel/laravel server 5.5 --prefer-dist
    php composer.phar create-project --prefer-dist laravel/laravel server "5.5.*"

Move composer.phar to /server

    cd server

    create .env using .env.example

    php artisan key:generate

    php artisan serve
    http://localhost:8000

Configure Your Database

    create database : school
    Update .env

Create Migration File

    php artisan make:migration create_notices_table --create=notices

    Add table columns

    public function up() {
        Schema::create('notices', function (Blueprint $table) {
            $table->increments('id');
            $table->string('title', 200);
            $table->text('description');
            // $table->string('nullable_column')->nullable();
            // $table->integer('user_id');
            $table->timestamps();
        });
    }

    public function down() {
        Schema::dropIfExists('notices');
    }

--------------------- OPTIONAL ---------------------

Add Sample notices - use Laravel’s seeds

    php artisan make:seeder NoticesTableSeeder

    Update seeder run methods as shown below

    NoticesTableSeeder.php
    public function run()
    {
        factory(App\Notice::class, 20)->create();
    }

Add Model Factories

    // app/database/factories/NoticeFactory.php

    <?php

    use Faker\Generator as Faker;

    $factory->define(App\Notice::class, function (Faker $faker) {
        // $users = App\User::pluck('id')->toArray();
        return [
            'title' => $faker->unique()->text,
            'description' => $faker->text,
            // 'user_id' => $faker->randomElement($users)
        ];
    });
--------------------- END ---------------------

##### Create Notice Model

    php artisan make:model Notice
    
Run the Migrations

    Create the tables for migrations
    php artisan migrate
 
    Create the sample notices
    php artisan db:seed --class=NoticesTableSeeder

    ------------------ OPTIONAL ------------------
    Note:
        You might get following error –

        [Illuminate\Database\QueryException]
        SQLSTATE[42000]: Syntax error or access violation: 1071 Specified key was too long; max key length is 767 bytes (SQL: alter table users add unique users_email_unique(email))
        [PDOException]
        SQLSTATE[42000]: Syntax error or access violation: 1071 Specified key was too long; max key length is 767 bytes

        To fix this all you have to do is edit your AppServiceProvider.php file and inside the boot method set a default string length:

        use Illuminate\Support\Facades\Schema;

        public function boot()
        {
            Schema::defaultStringLength(191);
        }
    ------------------ END ------------------

Application endpoints:

| URL             | HTTP Method | Operation |
|-----------------|-------------|-----------|
|/api/notices     | GET         | Returns an array of notices |
|/api/notices/:id | GET         | Returns the notice with id of :id |
|/api/notices     | POST        | Adds a new notice and return it. |
|/api/notices/:id | PUT         | Updates the notice with id of :id |
|/api/notices/:id | DELETE      | Deletes the notice with id of :id |

##### Create Notice Controller

    php artisan make:controller NoticeController

##### Define api routes in routes/api.php

    // get list of notices
    Route::get('notices','NoticeController@index');

    // get specific notice
    Route::get('notices/{id}','NoticeController@show');

    // create new notice
    Route::post('notices','NoticeController@store');

    // update existing notice
    Route::put('notices/{id}','NoticeController@update');

    // delete a notice
    Route::delete('notices/{id}','NoticeController@destroy');

##### Create a Notice resource

Resource for Notice, which will transform the eloquent model into the proper dataset, which we can return to the end user.

    php artisan make:resource Notice

Update Notice.php toArray method with below code:

// App/Http/Resources/Notice.php

```php
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'description' => $this->description,
            'created_at' => (string) $this->created_at,
            'updated_at' => (string) $this->updated_at
        ];
    }
```

Use above generated Notice resources inside Notice controller

    // App/Modules/BaseModule.php
```php
    <?php

    namespace App\Modules;

    class BaseModule {
        /**
         * Success response
         * 
         * @param
         * Sample arguments
         * $status = 201;
         * $data = [
         *     'data' => [
         *         'id' => 1
         *         'title' => 'Sample Title',
         *         ...
         *     ]
         * ];
         * $message = 'Data saved successfully';
         */
        protected function success($status, $data = [], $message = 'success')
        {
            return [
                'error' => false,
                'statusCode' => $status,
                'data' => $data,
                'message' => $message
            ];
        }

        /**
         * Error response
         * 
         * @param
         * Sample arguments
         * $status = 404;
         * $data = [];
         * $message = 'Data Not Found';
         */
        protected function error($status, $data = [], $message = 'error')
        {
            $response = [
                'error' => true,
                'statusCode' => $status,
                'data' => $data,
                'message' => $message
            ];

            error_log(json_encode($response));

            return $response;
        }
    }
```
    // App/Modules/NoticeModule.php
```php
    <?php
    namespace App\Modules;

    use App\Notice;
    use App\Http\Resources\Notice as NoticeResource;

    class NoticeModule extends BaseModule
    {
        /**
         * Returns all notices
         */
        public function list()
        {
            try {
                $notices = Notice::all();
                // $notices = Notice::paginate(10);
                // $notices = Notice::all()->sortByDesc("updated_at")->values();
                // $notices = Notice::paginate(10)->sortByDesc("updated_at")->values();

                $resources = NoticeResource::collection($notices);
                // Return a collection of notices
                return $this->success(200, $resources);
            } catch (\Exception $e) {
                error_log($e->getMessage());
                return $this->error(500, [], 'Error occurred while retrieving notices list');
            }
        }
     
        /**
         * Returns requested notice by given id
         * 
         * @param integer $id Id of the requested notice
         */
        public function get($id)
        {
            try {
                // Get the notice
                $notice = Notice::find($id);

                if (!$notice) {
                    return $this->error(404, [], 'Notice Not Found');
                }
         
                // Return a single notice
                $resource = new NoticeResource($notice);
                return $this->success(200, $resource);
            } catch (\Exception $e) {
                error_log($e->getMessage());
                return $this->error(500, [], 'Error occurred while retrieving notice');
            }
        }
     
        /**
         * Delete requested notice by given id
         * 
         * @param integer $id Id of the requested notice
         */
        public function destroy($id)
        {
            try {
                // Get the notice
                $notice = Notice::find($id);

                if (!$notice) {
                    return $this->error(404, [], 'Notice Not Found');
                }

                if ($notice->delete()) {
                    return $this->success(200, [], 'Notice deleted sucessfully');
                }

                return $this->error(500, [], 'Error occurred while deleting notice');
            } catch (\Exception $e) {
                error_log($e->getMessage());
                return $this->error(500, [], 'Error occurred while deleting notice');
            }
        }
     
        /**
         * Create notice
         * 
         * @param $data array
         * [
         *     "title" => "Sample notice title",
         *     "description" => "Sample notice description"
         * ]
         */
        public function create($data)
        {
            try {
                $notice = new Notice();

                // TODO: Validation

                $notice->title = $data['title'];
                $notice->description = $data['description'];

                if ($notice->save()) {
                    $resource = new NoticeResource($notice);
                    return $this->success(200, $resource, 'Notice created sucessfully');
                }

                return $this->error(500, [], 'Error occurred while creating notice');
            } catch (\Exception $e) {
                error_log($e->getMessage());
                return $this->error(500, [], 'Error occurred while creating notice');
            }
        }

        /**
         * Update notice
         * 
         * @param integer $id Id of the requested notice
         * @param $data array
         * [
         *     "title" => "Updated notice title",
         *     "description" => "Updated notice description"
         * ]
         */
        public function update($id, $data)
        {
            try {
                // Get the notice
                $notice = Notice::find($id);

                if (!$notice) {
                    return $this->error(404, [], 'Notice Not Found');
                }

                // TODO: Validation

                $notice->title = $data['title'];
                $notice->description = $data['description'];

                if ($notice->save()) {
                    $resource = new NoticeResource($notice);
                    return $this->success(200, $resource, 'Notice updated sucessfully');
                }
                
                return $this->error(500, [], 'Error occurred while updating notice');
            } catch (\Exception $e) {
                error_log($e->getMessage());
                return $this->error(500, [], 'Error occurred while updating notice');
            }
        }
    }
```
    // Update App/Http/Controllers/Controller.php
```php
    /**
     * Controller response
     *
     * @param
     * Sample arguments
     * $data = [
     *     'error' => false,
     *     'statusCode' => 200,
     *     'data' => [
     *         'id' => 1
     *         'title' => 'Sample Title',
     *         ...
     *     ],
     *     'message' => 'Success'
     * ]
     */
    protected function response($data)
    {
        $statusCode = $data['statusCode'];
        return response()->json($data, $statusCode);
    }
```
    // Update Notice controller
```php
    <?php

    namespace App\Http\Controllers;

    use Illuminate\Http\Request;
    use App\Modules\NoticeModule;

    class NoticeController extends Controller
    {
        /**
         * Returns all notices
         */
        public function index()
        {
            $noticeModule = new NoticeModule();
            $response = $noticeModule->list();
            return $this->response($response);
        }
     
        /**
         * Returns requested notice by given id
         * 
         * @param integer $id Id of the requested notice
         */
        public function show($id)
        {
            $noticeModule = new NoticeModule();
            $response = $noticeModule->get($id);
            return $this->response($response);
        }
     
        /**
         * Delete requested notice by given id
         * 
         * @param integer $id Id of the requested notice
         */
        public function destroy($id)
        {
            $noticeModule = new NoticeModule();
            $response = $noticeModule->destroy($id);
            return $this->response($response);
        }
     
        /**
         * Create notice
         * 
         * Sample json input
         * {
         *     "data": {
         *         "title": "Sample notice title",
         *         "description": "Sample notice description"
         *     }
         * }
         */
        public function store(Request $request)
        {
            $data = $request->input('data');
            $noticeModule = new NoticeModule();
            $response = $noticeModule->create($data);
            return $this->response($response);
        }

        /**
         * Update notice
         * 
         * @param integer $id Id of the requested notice
         */
        public function update(Request $request, $id)
        {
            $data = $request->input('data');
            $noticeModule = new NoticeModule();
            $response = $noticeModule->update($id, $data);
            return $this->response($response);
        }
    }
```

#### Test rest api
    curl -H 'content-type: application/json' -v -X GET http://localhost:8000/api/notices
    curl -H 'content-type: application/json' -v -X GET http://localhost:8000/api/notices/:id
    curl -H 'content-type: application/json' -v -X POST -d '{"data":{ "title":"test api","description":"I am gonna test notice api"} }' http://localhost:8000/api/notices
    curl -H 'content-type: application/json' -v -X PUT -d '{"data":{ "title":"test api updated","description":"I am gonna test notice api updated"} }' http://localhost:8000/api/notices/:id
    curl -H 'content-type: application/json' -v -X DELETE http://localhost:8000/api/notices/:id

    Advanced Rest Client:

    GET http://localhost:8000/api/notices
    GET http://localhost:8000/api/notices/4
    DELETE http://localhost:8000/api/notices/43

    POST http://localhost:8000/api/notices
        Headers: content-type: application/json
        Body:
        {
            "data": {
                "title": "Test api create",
                "description": "I am going to test create notice"
            }
        }

    PUT http://localhost:8000/api/notices/8
        Headers: content-type: application/json
        Body:
        {
            "data": {
                "title": "Test api update",
                "description": "I am going to test update notice"
            }
        }

#### CORS handling

    php artisan make:middleware Cors

Cors.php
```php
    return $next($request)
        ->header('Access-Control-Allow-Origin', '*')
        ->header('Content-Type', 'application/json')
        ->header('Access-Control-Allow-Methods', 'POST, GET, PUT, DELETE, OPTIONS')
        ->header('Access-Control-Allow-Headers', 'Origin, Content-Type, Authorization, X-Requested-With, X-HTTP-Method-Override, Accept');
```

Register middleware in Kernel.php
```php
    protected $middleware = [
        ....
        \App\Http\Middleware\Cors::class,
    ];

    protected $routeMiddleware = [
        ....
        'cors' => \App\Http\Middleware\Cors::class,
    ];
```

Use middleware in routes
```php
    Route::group(['middleware' => 'cors'], function () {

        //get list of notices
        Route::get('notices', 'NoticeController@index');
        ...

    });
```
    OR 
```php
    // get list of notices
    Route::get('notices', 'NoticeController@index')->middleware('cors');
```


































































