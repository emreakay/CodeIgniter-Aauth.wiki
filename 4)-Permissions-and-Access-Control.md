Permissions is the most important Aauth.  
In Aauth you can set permissions of a group. You cannot give access to a user directly. If you want to give an access to a user, you can give permissions to his/her group, or you must create a group, and add user to this newly created group and then give permissions to group.  
In Aauth if user is not 

### create_perm($perm_name, $definition='')
creates new permission rule and returns new permissions id

### update_perm($perm_id, $perm_name, $definition=false)
updates permission

### delete_perm($perm_id)
removes a permission. Be careful.

### control($perm_par = false)
It is a special function which control if a current user has permission (described below) for given permisiion rule to see page.
$perm_parm can be id or name of rule.
If user doesn't have permission, it stops the execution of script and shows a message (can be changed from config file)
If user has permission, it updates user's last activity date-time
if perm_par is not given just control user logged in or not and returns true/false

i recommend you to use this function inside every conrtollers' constructer.

For example to control access of a user for permission rule with id 5
```php
$this->aauth->control(5)
```

to control 'bla' permission
```php
$this->aauth->control('bla')
```

### is_allowed($perm_par, $group_par=false)
checks if a group has permissions for given permition rule  
if group_par is empty function checks all groups of current user if one of them has permission, it returns true
admin authorized for anything

### allow($group_par, $perm_par)
allow a group (members of a group) to access given permission rule. group_par and perm_par can be id or name.  
to check 'mod' has permission to 'new_message'
```php
$this->aauth->allow('mod', 'new_message')
```
to check not logged users has permissions to rule with id=4
```php
$this->aauth->allow('public', 4)
```