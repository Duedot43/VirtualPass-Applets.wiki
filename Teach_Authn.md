# Teacher authentication docs
The authentication system for the teacher portal is quite simple<br>
The file name must be named `teacher_auth.php` and located in the `usr_pre_fls` folder of VirtualPass<bt>
It **must** have a PHP function named `auth` while accepting the variables `$uname` and `$passwd` in that order<br>
The function must return a 1 upon authentication success and anything else for failure this failure value is displayed in the user's browser if authentication has failed.<br>
## Code example
```php
<?php
function auth($uname, $passwd){
    if ($uname == "bob" and $passwd == "joe"){
        return 1;
    } else{
        return "Auth failed!";
    }
}
?>
```
This will grant access to the portal if the username is `bob` and the password is `joe`