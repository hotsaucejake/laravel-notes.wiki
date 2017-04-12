[Eloquent](https://laravel.com/docs/5.4/eloquent) is Laravel's Active Record implementation, which allows each of your models to be associated with a companion database table.

````
php artisan make:model Task -m
````

If we're starting from the beginning of a project, create the Task model and migration.  If the migration is created previously you can omit the ````-m```` flag.

It's probably a good idea to go ahead and create the model with the migration (maybe the controller too?).

## Query Scopes

A query scope is a wrapper around a particular query.

````php
...

class Task extends Model
{

   public function scopeIncomplete($query)
   {

      return $query->where('completed', 0);

   }

}
````

In the ````routes/web.php```` file you can return ````Task::incomplete()->get();```` to return all incomplete tasks.