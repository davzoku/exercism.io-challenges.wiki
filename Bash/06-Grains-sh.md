# Grains in Bash
<!-- *First Completed: 22/01/2018* -->

*Code Updated on: 24/01/2018*

*Written on: 24/01/2018*

```bash
#!/usr/bin/env bash

INPUT=$1

if (($INPUT < 1 || $INPUT > 64)); then
	echo "Error: invalid input"
	exit 1

else
	grainCount=$(( 2**(${INPUT}-1) ))
    # remove prefix
	echo ${grainCount#-}
fi
```

This exercise is based on the [Wheat and Chessboard problem](https://en.wikipedia.org/wiki/Wheat_and_chessboard_problem). The pattern goes like this:

| Input | Output              |
|-------|---------------------|
| 1     | 1                   |
| 2     | 2                   |
| 3     | 4                   |
| 4     | 8                   |
| ...   | ...                 |
| 32    | 2147483648          |
| 64    | 9223372036854775808 |

The program should only accepts input values from 1 to 64, based on the number of tiles on the chessboard. If input is less than 1 or more than 64, it should throw an error.

And the series can be simplify into:

- Output = 2<sup>(Input - 1)</sup>


## Explanation

The exercise looks simple, if you figured out the formula and understand the chessboard problem. However, the result of 64 produces an overflow, resulting in the output of -9223372036854775808.

At first I hardcoded a case to return a postive `9223372036854775808` to resolve the issue.

Fortunately, I learn a few more tricks after looking at other solutions.

**Variant 1:**
```bash
	echo ${grainCount/-/ }
```

**Variant 2:**
```bash
	echo ${grainCount#-}
```
I took me quite a while to figure out what is going on until I found this [Bash Scripting Cheatsheet](https://devhints.io/bash).

- Variant 1 **substitutes** "-" for an empty space.

- Variant 2 **removes** "-" from the prefix.

Both of this method effectively converts the overflow value into its absolute value. The cheatsheet also shows other forms of manipulation.
