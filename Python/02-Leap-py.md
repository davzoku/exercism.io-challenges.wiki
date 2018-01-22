# Leap in Python
<!-- *First Completed: 12/01/2018* -->
*Code Updated on: 22/01/2018*

*Written on: 22/01/2018*

```python
# import calendar

def is_leap_year(year):
    return year % 4 == 0 and year % 100 != 0 or year % 400 == 0
    # return calendar.isleap(year)
```
## Exercise requirements
- Test if input is leap year or not.

## Explanation
Given the clue in `README.md` that a leap year is:
```text
on every year that is evenly divisible by 4
  except every year that is evenly divisible by 100
    unless the year is also evenly divisible by 400
```
Below is the literal conversion into Python code:
```python
year % 4 == 0 and
year % 100 != 0 or
year % 400 == 0
```

## Alternative

A quick lookup on the [calendar module](https://www.w3resource.com/python/module/calendar/isleap.php) in Python, I discovered that you could skip the math using the `isleap()` method.

## Learning points
- Arithmetic operators in python
- Look for good stuff in the [python modules index](https://docs.python.org/3/py-modindex.html)
