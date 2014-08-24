**Copy these files into your project**

> _application/libraries/Aauth.php_
> _application/config/aauth.php_
> _application/controller/example.php_

**Import sql file from**

> _sql/aauth_v2.sql_

## Configuration ##

You must set up database connections from 
>  _application/config/database.php_

You can also make some changes on 
> _application/config/aauth.php_

***

## Loading ##
Before you stary using Aauth, you first initilize it automaticly by using autoload or manually.

```php
$this->load->library("Aauth");
```

## Example Controller ##
In this example we are loading Aauth from constructer, but it is better to load automatically.  
Here is simple controller.

```php
class Example extends CI_Controller {

    public function __construct() {
        parent::__construct();
        // Your own constructor code
        $this->load->library("Aauth");
    }
}
```

Lets create a function to login. ( See [User Operations](https://github.com/emreakay/CodeIgniter-Aauth/wiki/2%29-User-Operations) for more details )
```php
    public function login() {

        if ($this->aauth->login('admin@admin.com', 'password', true)){
             echo 'OK. You are logged in';
        }
            
    }
```

function for creating new user (sign up)
```php
    public function create_user() {

        if ( $this->aauth->create_user('ali@ali.com','pasword','Mr Ali') ){
             echo 'OK. Succesful register';
        } else {
            echo 'Please fix the issues below';
            echo $this->aauth->create_user->get_errors();
        }            
    }
```

Lets create another function to allow a group for example public to access to read comments and allow mods to delete comments ( See [Permissions and Access Control](https://github.com/emreakay/CodeIgniter-Aauth/wiki/4%29-Permissions-and-Access-Control) for more details )
```php
    public function allow() {

        $this->aauth->allow('public', 'read_comment',)
        $this->aauth->allow('mods', 'delete_comment',)
             
        }
```

Lets check is user logged in or not
```php
    public function is_loggedin() {

        if ( $this->aauth->is_loggedin() ){
             echo 'OK. You are logged in';
        } else {
             echo 'you must login';
        }            
    }
```


Ok thats it.  

***

```php
class Example extends CI_Controller {

    public function __construct() {
        parent::__construct();
        // Your own constructor code
        $this->load->library("Aauth");
    }

    public function login() {

        if ($this->aauth->login('admin@admin.com', 'password', true)){
             echo 'OK. You are logged in';
        }
            
    }

    public function create_user() {

        if ( $this->aauth->create_user('ali@ali.com','pasword','Mr Ali') ){
             echo 'OK. Succesful register';
        } else {
            echo 'Please fix the issues below';
            echo $this->aauth->create_user->get_errors();
        }            
    }

    public function allow() {

        $this->aauth->allow('public', 'read_comment',)
        $this->aauth->allow('mods', 'delete_comment',)
             
        }

    public function is_loggedin() {

        if ( $this->aauth->is_loggedin() ){
             echo 'OK. You are logged in';
        } else {
             echo 'you must login';
        }            
    }

}

```




