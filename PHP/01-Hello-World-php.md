# Hello World in PHP
*First Completed: 19/01/2018*

*Written on: 22/01/2018*

```php
<?php

function helloWorld()
{
	return 'Hello, World!';
}

?>
```

This exercise is pretty straight forward and only requires us to return a fixed string.

**To run php test**
```
phpunit hello-hello_world_test.php
```

**To submit**
```
exercism submit hello-world.php
```

## Learning points:
**[echo vs return](https://stackoverflow.com/questions/9387765/what-is-the-difference-between-php-echo-and-php-return-in-plain-english)**
  - use `return` since you want to "return" a result upon completion of the function and `echo` simply prints the result on screen.
