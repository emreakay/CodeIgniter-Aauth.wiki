with Aauth v2 you can define user specified variables or sytem variables for all users.

### set_user_var( $key, $value, $user_id = false )
Set User Variable as key value
if variable not set before, it will ve set
if set, overwrites the value

### unset_user_var( $key, $user_id = false )
Unset User Variable as key value

### get_user_var( $key, $user_id = false)
Get User Variable by key
Return string of variable value or false when not found.


### set_system_var( $key, $value )
Set Aauth System Variable as key value
if variable not set before, it will be set
if set, overwrites the value


### unset_system_var( $key  )
Unset Aauth System Variable

### get_system_var( $key )
Get Aauth System Variable by key
Return string of variable value or false

