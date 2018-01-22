# Hamming in PHP
*First Completed: 19/01/2018*

*Written on: 22/01/2018*

```php
<?php

function distance($a, $b)
{
    if (strlen($a) != strlen($b)) {
        throw new InvalidArgumentException('DNA strands must be of equal length.');
    }
    $arr1 = str_split($a);
    $arr2 = str_split($b);
    $result = 0;
    for ($i = 0; $i < strlen($a); $i++){
        if($a[$i] != $b[$i]){
            $result +=1;
        }
	}
    return $result;
}
?>
```

## Exercise requirements:
  - given 2 string of equal length, count the number of times the characters are different and that is the Hamming distance.

  - If the 2 input strings are different, we have to raise a `InvalidArgumentException` exception with a fixed error message string given in `hamming_test.php`

## Learning points:
- Error handling syntax
- Use `strlen` to get string length like `len` for Python
- Use `strlen` for strings and `sizeof` for arrays
- `str_split` converts a string to an array
