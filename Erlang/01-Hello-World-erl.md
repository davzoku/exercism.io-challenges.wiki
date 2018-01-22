# Hello World in Erlang
*First Completed: 22/01/2018 *

*Written on: 22/01/2018*

```erlang
-module(hello_world).

-export([hello/0, test_version/0]).

hello() -> "Hello, World!".

test_version() -> 2.
```

This exercise is pretty straight forward and only requires us to return a fixed string.

At first glance, I thought `fwrite` is needed, but it isn't.
```
hello() -> io:fwrite("Hello, World!").
```

**To test using rebar3**
```
rebar3 eunit
```

**To submit**
```
exercism submit src/hello_world.erl
```

## Learning points:
- Remember to use `.` as statement terminators like `;` in C++
