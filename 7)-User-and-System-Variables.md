with Aauth v2 you can define user specified variables or sytem variables for all users.

### set_user_var( $key, $value, $user_id = false )
Set User Variable as key value
if variable not set before, it will ve set
if set, overwrites the value

```php
$this->aauth->set_user_var("phone","+90 532 343 22 34");
$this->aauth->set_user_var("address","Kardesler Building, Cakmaklar Street No:34 Sutluce / Istanbul");
``` 

### unset_user_var( $key, $user_id = false )
Unset User Variable as key value
```php
$this->aauth->unset_user_var("phone");
``` 

### get_user_var( $key, $user_id = false)
Get User Variable by key
Return string of variable value or false when not found.

```php
$this->aauth->get_user_var("phone");
``` 

### set_system_var( $key, $value )
Set Aauth System Variable as key value
if variable not set before, it will be set
if set, overwrites the value


### unset_system_var( $key  )
Unset Aauth System Variable

### get_system_var( $key )
Get Aauth System Variable by key
Return string of variable value or false

