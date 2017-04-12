````
php artisan make:migration create_tasks_table --create=tasks
````

Create a ````CreateTasksTable```` class migration with a 'tasks' table in the ````up()```` method.

> routes/web.php

You can return database queries via routes
````php
Route::get('/', function () {
   $tasks = DB::table('tasks')->get();

   return $tasks;
});
````
or
````php
Route::get('/', function () {
   $tasks = DB::table('tasks')->get();

   return view('welcome', compact('tasks'));
});
````

