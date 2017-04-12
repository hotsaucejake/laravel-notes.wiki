Controllers are the middlemen.

### Old routes/web.php

````php
use App\Task;

Route::get('/tasks', function() {

   $tasks = Task::all();

   return view('tasks.index', compact('tasks'));

});

Route::get('/tasks/{task}', function ($id) {
 
   $task = Task::find($id);

   return view('tasks.show', compact('task'));

});
````

### New routes/web.php

````php
Route::get('/tasks', 'TasksController@index');

Route::get('tasks/{task}', 'TasksController@show');
````

### TasksController.php
````php
public function index()
{

   $tasks = Task::all();

   return view('tasks.index', compact('tasks'));

}

public function show($id)
{

   $task = Task::find($id));

   return view('tasks.show', compact('task'));

}

````