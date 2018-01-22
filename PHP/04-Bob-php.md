# Bob in PHP
*First Completed: 20/01/2018*

*Written on: 22/01/2018*

```php
<?php

class Bob {
	function respondTo($input){
	if (preg_match('/^\s*$/', $input)){
        return "Fine. Be that way!";
    }
    else if (preg_match('/[A-Z]/', $input) &&
            !preg_match('/[a-z]/', $input)){
        return "Whoa, chill out!";
    }
    else if (preg_match('/\?\s*$/', $input)){
        return "Sure.";
    }
	else {    
    	return "Whatever.";
    	}
    }
}
?>
```

## Exercise requirements:
Bob is a regular expression(regex) exercise.
  1. If input is a question aka ending with a ?, return "Sure."
  2. If input is all caps, return "Whoa, chill out!"
  3. if input is whitespace, return "Fine. Be that way!"
  4. Else, return "Whatever."

## Explanation

- To accomplish 1, the regex is `'/\?\s*$/'`. This regex string check for a `?` and accepts the string if it ends with 0 or more whitespace characters.
- To accomplish 2 isn't that straightforward as I couldn't get `IntlChar::isupper($input)` to work. Thus, I placed 2 `preg_match` statements which accepts uppercase and rejects lowercase characters.
- To accomplish 3, the regex is simply `'/^\s*$/'` which accepts 0 or more whitespace characters, beginning and end.

## Regex Resources
- [Regex Cheatsheet](http://www.rexegg.com/regex-quickstart.html)
- [Online Regex testing tool](https://regexr.com/)

## Learning points
- Using `preg_match` function
- Delimiters are required for PHP regex strings; ie. `'/^\s*$/'` works but '^\s*$' don't.
