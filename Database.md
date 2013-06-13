Simplify Db is composed of three main components defined by these interfaces:
* Simplify_Db_DatabaseInterface: represents the DBMS
* Simplify_Db_QueryObjectInterface: defines a fluent interface for writing and executing queries
* Simplify_Db_QueryResultInterface: defines an interface for retrieving the result of a query

Together, they provide a [fluent interface](http://en.wikipedia.org/wiki/Fluent_interface) that makes it easier to write database queries.

Simplify implements these interfaces using PDO.

## Usage example:

    require_once('vendor/simplify/simplify/lib/simplify.php');
    
    $config = s::config();
    
    $config['database'] = array(
      'default' => array(
        // global
        '*' => array(
          'host' => 'localhost',
          'username' => 'root',
          'password' => '***',
          'name' => 'amplify',
          'charset' => 'utf8'
        )
      )
    );
    
    $params = array(
      'email' => s::request()->post('email'),
      'password' => s::request()->post('password'),
    );
    
    $user = s::db()
      ->query()
      ->from('acl_users')
      ->where('user_email = :email')
      ->where('user_password = :password')
      ->execute($params)
      ->fetchRow();
