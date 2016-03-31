Simplify Db is composed of three main components defined by these interfaces:

* \Simplify\Db\DatabaseInterface: represents the DBMS
* \Simplify\Db\QueryObjectInterface: defines a fluent interface for writing and executing queries
* \Simplify\Db\QueryResultInterface: defines an interface for retrieving the result of a query

Together, they provide a [fluent interface](http://en.wikipedia.org/wiki/Fluent_interface) that makes it easier to write database queries.

Simplify implements these interfaces using PDO.

## Configuration

```php
$config = \Simplify::config();

$config['database'] = array(
    'default' => array(
        // global
        '*' => array(
            'host' => 'localhost',
            'username' => 'simplify',
            'password' => 's1mpl1fy',
            'name' => 'simplify',
            'charset' => 'utf8'
        ),

        // production
        'production' => array(
            'name' => 'simplify_prod',
            'matchHost' => 'www.simplify.com'
        ),

        // dev
        'dev' => array(
            'name' => 'simplify_dev',
            'matchHost' => 'dev.simplify.com'
        ),
    )
);
```

## Basic usage example:

```php
$params = array(
    'email' => \Simplify::request()->post('email'),
    'password' => \Simplify::request()->post('password'),
);

$user = \Simplify::db()
    ->query()
    ->from('users')
    ->where('user_email = :email')
    ->where('user_password = :password')
    ->execute($params)
    ->fetchRow();
```
