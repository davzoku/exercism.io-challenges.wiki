# Reverse String in Bash
*First Completed: 14/01/2018*

*Written on: 22/01/2018*

```bash
#!/usr/bin/env bash
INPUT=$*
echo "$INPUT" | rev
```

## Exercise requirements

1. Reverse a string

## Explanation

- Understanding positional parameters in bash

  For example,
  ```bash
  ./script.sh Hello World

  $0 = script.sh
  $1 = Hello
  $2 = World

  ./script2.sh "Hello World"
  $0 = script2.sh
  $1 = Hello World

  $* = "list of the positional parameters"
  ```
Taking a quick look at the `reverse_string_test.sh`, all the test variables are bound within double quotes. Thus, `$1` will meet the test requirements as well.

- A pipeline `|` separates commands. Each command reads the previous command’s output.

- `rev` is an utility that reverses output.
