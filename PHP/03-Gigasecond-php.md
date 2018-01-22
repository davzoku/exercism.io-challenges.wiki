# Gigasecond in PHP
<!-- *First Completed: 19/01/2018* -->

*Code Updated on: 22/01/2018*

*Written on: 22/01/2018*

```php
<?php

const GIGASECOND = 10**9;
/*     PT = Time Period; S = Seconds */
function from($date){
	return (clone $date) -> add(new DateInterval('PT'.GIGASECOND.'S'));
}
?>
```

## Exercise requirements
  - add 10^9 seconds to a given date input

## Explanation
 - For reusability, I declared a gigasecond as a constant.
 - `10**9` = 10 raised to the power of 9; instead of typing 0s.
 - To avoid changing the input variable, I clone the `$date` input and add a Gigasecond to it.
 - `DateInterval` takes in a string input in the form of `PT10000000000S`. This is the same as `'PT'.GIGASECOND.'S'` where `.` is a string concatenation operator, PT is Time Period and S is seconds.

## Learning points
- Using PHP's native `DateTime` class
