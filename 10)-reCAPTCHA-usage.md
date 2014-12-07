to use reCAPTCHA with aauth 

### 1. setup the `application/config/aauth.php`
```
1. turn recaptcha_active from false to true
2. register your website on https://www.google.com/recaptcha/admin
3. insert the reCAPTCHA siteKey and secret that you got from the registration 
4. (optional) set 'recaptcha_login_attempts' 
```

### 2. place the captcha field in layout 
its simply you need only to place `echo $this->aauth->generate_recaptcha_field();` in your layout 

### how 'recaptcha_login_attempts' works
(X = recaptcha_login_attempts)
on the Xth login attempt appears the captcha field

#### css class from recaptcha field is 'g-recaptcha'