# Hello World in Bash
<!-- *First Completed: 14/01/2018* -->

*Code Updated on: 24/01/2018*

*Updated on: 24/01/2018*

```bash
#!/usr/bin/env bash
echo "Hello, World!"
```

This exercise is pretty straight forward and only requires us to `echo` a fixed string.

## Learning points

**Shebang**
- `#!/usr/bin/env bash` or `#!/bin/bash`
- Initially I used a hardcoded shebang `#!/bin/bash` which specify the location of bash on my machine. This may be trivial for this case but it might produce varying results on different machines if the path to  the executable, eg Perl is installed differently.
- Pick your poison. For the discussion of which is better, you may [visit](https://unix.stackexchange.com/questions/29608/why-is-it-better-to-use-usr-bin-env-name-instead-of-path-to-name-as-my) this.

**To test using bats**

```
bats hello_world_test.sh
```

**To submit**
```
exercism submit hello_world.sh
```
