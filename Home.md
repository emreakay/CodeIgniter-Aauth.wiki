***
Aauth is a User Authorization Library for CodeIgniter 2.x, which aims to make easy some essential jobs such as login, permissions and access operations. Despite ease of use, it has also very advanced features like private messages, groupping, access management, public access etc..

After Quick Start, Take a look [detailed Documentation from wiki](https://github.com/emreakay/CodeIgniter-Aauth/wiki/_pages)  

## Quick Start 
***
Let's start :)  
Firstly we will load Aauth Library to system
```php
$this->load->library("Aauth");
```
thats OK.  

Now we will create 2 new users, Ali and John 
```php
$this->aauth->create_user('ali@ali.com','alispass','Ali Akay')
$this->aauth->create_user('john@john.com','johnspass','John Button')
```  
thats it. now we have two users.

Lets Create two group president and commons :)
```php
$this->aauth->create_group('president');
$this->aauth->create_user('commons');
```  
ok now we have two groups.

Lets create a permission 'incrase_tax'

