# Leap in Erlang
*First Completed: 22/01/2018*

*Written on: 22/01/2018*

```erlang
-module(leap).
-export([leap_year/1, test_version/0]).

leap_year(Year) -> (Year rem 4 == 0) and (Year rem 100 /= 0) or (Year rem 400 == 0).

% leap_year(Year) -> calendar:is_leap_year(Year).

test_version() -> 3.
```

## Exercise requirements
- Test if input is leap year or not.

## Explanation
```erlang
(Year rem 4 == 0) and
(Year rem 100 /= 0) or
(Year rem 400 == 0).
```
Since I already solved this in [Python](https://github.com/davzoku/exercism.io-challenges/wiki/02-Leap-py), I just copied the logic and converted it into Erlang syntax.

I was initially surprised that Erlang doesn't use `%` as the modulus operator. It is logical since `%` is used for comments in Erlang.

**Arithmetic Differences**

| Erlang | Python         |
|--------|----------------|
| rem    | % (Modulus)    |
| /=     | != (Not Equal) |

For full comparsion: [Erlang](https://www.tutorialspoint.com/erlang/erlang_operators.htm), [Python](https://www.tutorialspoint.com/python/python_basic_operators.htm)

**Calendar Module**
```erlang
leap_year(Year) -> calendar:is_leap_year(Year).
```
Taking a quick look at other solutions on Exercism, I discovered that `is_leap_year` method is included in the `calendar` module without having to go through the arithmetic operations.

Always look at other solutions!

## Learning points:
- Arithmetic operators in Erlang
- Or just use the `calendar` module!
