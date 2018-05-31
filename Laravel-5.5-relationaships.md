https://appdividend.com/2017/10/11/laravel-eloquent-relationships/

#### Laravel Eloquent Relationships

#### Step 1: Setup Laravel 5.5 project

composer create-project laravel/laravel --prefer-dist Relationships

.env

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=relationship
DB_USERNAME=root
DB_PASSWORD=password

php artisan key:generate

php artisan serve

#### Now, we need to make Three tables to build the relationships between them.

    - Orders table
    - Items table
    - Invoice table

php artisan make:migration create_items_table
php artisan make:migration create_orders_table
php artisan make:migration create_invoice_table

Define the Schema of these tables.

// create_items_table
```php
Schema::create('items', function (Blueprint $table) {
    $table->increments('id');
    $table->string('item_name');
    $table->integer('price');
    $table->timestamps();
});
```
// create_orders_table
```php
Schema::create('orders', function (Blueprint $table) {
    $table->increments('id');
    $table->integer('user_id');
    $table->integer('item_id');
    $table->timestamps();
});
```
// create_invoice_table
```php
Schema::create('invoice', function (Blueprint $table) {
    $table->increments('id');
    $table->integer('user_id');
    $table->integer('order_id');
    $table->integer('paid_amount');
    $table->timestamps();
});
```
Schema migration

php artisan migrate

#### Step 2: Fill the dummy data into the database.

php artisan make:seeder UsersTableSeeder
php artisan make:seeder ItemsTableSeeder
php artisan make:seeder OrdersTableSeeder
php artisan make:seeder InvoiceTableSeeder

```php
<?php

use Illuminate\Database\Seeder;

class UsersTableSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        DB::table('users')->insert([
            'name' => str_random(10),
            'email' => str_random(10).'@gmail.com',
            'password' => bcrypt('secret'),
        ]);
        DB::table('users')->insert([
            'name' => str_random(10),
            'email' => str_random(10).'@gmail.com',
            'password' => bcrypt('secret'),
        ]);
        DB::table('users')->insert([
            'name' => str_random(10),
            'email' => str_random(10).'@gmail.com',
            'password' => bcrypt('secret'),
        ]);
        DB::table('users')->insert([
            'name' => str_random(10),
            'email' => str_random(10).'@gmail.com',
            'password' => bcrypt('secret'),
        ]);
        DB::table('users')->insert([
            'name' => str_random(10),
            'email' => str_random(10).'@gmail.com',
            'password' => bcrypt('secret'),
        ]);
    }
}
```
```php
<?php

use Illuminate\Database\Seeder;

class ItemsTableSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        DB::table('items')->insert([
            'item_name' => 'mobile',
            'price' => 1000
        ]);
         DB::table('items')->insert([
            'item_name' => 'laptop',
            'price' => 2000
        ]);
          DB::table('items')->insert([
            'item_name' => 'camera',
            'price' => 500
        ]);
           DB::table('items')->insert([
            'item_name' => 'ipod',
            'price' => 200
        ]);
            DB::table('items')->insert([
            'item_name' => 'tabs',
            'price' => 800
        ]);
    }
}
```
```php
<?php

use Illuminate\Database\Seeder;

class InvoiceTableSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        DB::table('invoice')->insert([
            'user_id' => 1,
            'order_id' => 1,
            'paid_amount' => 1000
        ]);
        DB::table('invoice')->insert([
            'user_id' => 3,
            'order_id' => 2,
            'paid_amount' => 4000
        ]);
        DB::table('invoice')->insert([
            'user_id' => 4,
            'order_id' => 4,
            'paid_amount' => 1000
        ]);
        DB::table('invoice')->insert([
            'user_id' => 5,
            'order_id' => 5,
            'paid_amount' => 1000
        ]);
        DB::table('invoice')->insert([
            'user_id' => 2,
            'order_id' => 3,
            'paid_amount' => 1000
        ]);
    }
}
```
```php
<?php

use Illuminate\Database\Seeder;

class OrdersTableSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        DB::table('orders')->insert([
            'user_id' => 1,
            'item_id' => 1
        ]);
        DB::table('orders')->insert([
            'user_id' => 1,
            'item_id' => 5
        ]);
        DB::table('orders')->insert([
            'user_id' => 2,
            'item_id' => 2
        ]);
        DB::table('orders')->insert([
            'user_id' => 4,
            'item_id' => 3
        ]);
        DB::table('orders')->insert([
            'user_id' => 5,
            'item_id' => 1
        ]);
    }
}
```
// DatabaseSeeder.php 
```php
<?php

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        $this->call(UsersTableSeeder::class);
        $this->call(ItemsTableSeeder::class);
        $this->call(OrdersTableSeeder::class);
        $this->call(InvoiceTableSeeder::class);
    }
}
```

php artisan db:seed

#### Step 3: Make models for all these new three tables.

php artisan make:model Item
php artisan make:model Order
php artisan make:model Invoice

#### One To Many Relationships

A “one-to-many” relationship is generally used to define relationships where a single or one model owns any amount of the other models.

User can have multiple Orders.

// User model
```php
    public function orders() {
        return $this->hasMany(Order::class);
    }
```
Get all orders for specific user

$orders = App\User::find(1)->orders;

If your table’s local Primary Key is different then id and Foreign Key is different then user_id then, you need to specify in the further arguments like this.

// User model
```php
    public function orders() {
        return $this->hasMany('App\Order', 'foreign_key', 'local_key');
    }
```
One To Many (Inverse)

access the user that has placed the order.
Order belongs to user

// Order.php
```php
    public function user() {
        return $this->belongsTo(User::class);
    }
```
Get user for specific order

$user = App\Order::find(2)->user;

------- Optional --------

Step 3: Define one to one relationship.

User has account
Account belongs to user

// User.php
```php
    public function account() {
       return $this->hasOne('App\Account');
    }
```
// Account.php
```php
    public function user() {
        return $this->belongsTo('App\User');
    }

php artisan make:controller UserController
php artisan make:controller OrderController

```php
/**
 * Transform the resource into an array.
 *
 * @param  \Illuminate\Http\Request
 * @return array
 */
public function toArray($request)
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'posts' => PostResource::collection($this->whenLoaded('posts')),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```
---------- end ----------

https://laravel.com/docs/5.5/eloquent-resources

php artisan make:resource User
php artisan make:resource Order
php artisan make:resource Item

// Resources/Item.php
```php
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'item_name' => $this->item_name,
            'price' => $this->price,
            'created_at' => (string) $this->created_at,
            'updated_at' => (string) $this->updated_at,
        ];
    }
```
// Resources/User.php
```php
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            // 'orders' => Order::collection($this->whenLoaded('orders')),
            'orders' => Order::collection($this->posts),
            'created_at' => (string) $this->created_at,
            'updated_at' => (string) $this->updated_at,
        ];
    }
```
// Resources/Order.php
```php
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'user_id' => $this->user_id,
            'item_id' => $this->item_id,
            // 'user' => new User($this->whenLoaded('user')),
            'user' => new User($this->user),
            'created_at' => (string) $this->created_at,
            'updated_at' => (string) $this->updated_at,
        ];
    }
```
// OrderController.php
```php
public function index()
    {
        error_log("INDEX");

        try {
            $orders = Order::all();
            error_log(json_encode($orders));

            $resources = OrderResource::collection($orders);

            error_log("---------------------------------");

            error_log(json_encode($resources));
            // Return a collection of orders
        } catch (\Exception $e) {
            error_log($e->getMessage());
            return $this->error(500, [], 'Error occurred while retrieving notices list');
        }
    }
```