#Install using composer

`composer require systeminc/laravel-admin`

Add the service provider to the `providers` array in `config/app.php`:

```php
SystemInc\LaravelAdmin\AdminServiceProvider::class,
```

If you want to use this package as a facade, add this line to the `$aliases` array in `config/app.php`.

```php
'SLA' => SystemInc\LaravelAdmin\Facades\SLA::class,
```

Start package installation by running instal command below:

```bash
php artisan laravel-admin:instal
```

Note that this installation uses migrations, so you must run it from a machine that has access to your database.

For instance, if you use Vagrant, you will have to do `vagrant ssh` first, go to your project directory, and run this instal command. The same way you run your standard Laravel's migration command.