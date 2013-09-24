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

Functions and explanations below
### login($email, $pass, $remember = FALSE)
Logs user into system, if remember is optional. if you set remember as TRUE, it will remember as specified time, unless it will remember just CodeIgniter's session time.

```php
$this->aauth->login('admin@admin.com', 'password', true)
```

without remember
```php
$this->aauth->login('admin@admin.com', 'password')
```
### logout() 
Clears all sessions of current user
```php
$this->aauth->logout()
```
### control($perm_par = false)
It is a special function which control if a current user has permission (described below) for given permisiion rule to see page.
$perm_parm can be id or name of rule.
If user doesn't have permission, it stops the execution and shows a message (can be changed from config file)
If user has permission, it updates user's last activity date-time
if perm_par is not given just control user logged in or not

i recommend you to use this function inside every conrtollers' constructer.

to control access of a user for permission rule with id 5
```php
$this->aauth->control(5)
```

to control 'bla' permission
```php
$this->aauth->control('bla')
```

### login_fast($user_id)
logins by using only user_id 
```php
$this->aauth->login_fast(1)
```
### is_loggedin()
checks if user logged in, returns true or false
```php
$this->aauth->is_loggedin()
```
### create_user($email, $pass, $name='') 
creates user, it also send vertificaton e-mail if verification is set as true from Aauth config file.
```php
$this->aauth->create_user('user@example.com', 'example_pass', 'Optional Name')
```

Document will continue when i find time to write it :)