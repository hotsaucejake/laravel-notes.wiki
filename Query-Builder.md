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

### Example loadout

> routes/web.php

````php
Route::get('/tasks', function () {
   $tasks = DB::table('tasks')->latest()->get();

   return view('tasks.index', compact('tasks'));
});

Route::get('/tasks/{task}', function ($id) {
   $task = DB::table('tasks')->find($id);

   return view('tasks.show', compact('task'));
});
````
You will then need to create the subsequent views to display output.
````resources/views/tasks/index.blade.php```` and ````resources/views/tasks/show.blade.php````
