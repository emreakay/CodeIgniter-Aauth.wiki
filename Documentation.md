Aauth is a User Authorization Library for CodeIgniter 2.x, which aims to make easy some essential jobs such as login, permissions and access operations. Despite ease of use, it has also very advanced features like private messages, groupping, access management, public access etc..

## Intallation ##

**Copy these files into your project**

> _application/libraries/Aauth.php_
> _application/config/aauth.php_
> _application/controller/example.php_

**Import sql file from**

> _sql/aauth.sql_

## Configuration ##

You must set up database connections from 
>  _application/config/database.php_

You can also make some changes on 
> _application/config/aauth.php_

***

## Usage ##
Before you stary using Aauth, you first initilize it automaticly by using autoload or manually.

```php
$this->load->library("Aauth");
```


Document will continue when i find time to write it