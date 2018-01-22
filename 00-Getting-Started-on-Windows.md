# Getting Started on Windows

This guide assumes you are already able to run the particular language on your machine. It will only cover steps to install the testing framework (if required), and exercism-specific steps like fetching and submitting exercises.

## Helpful Tips

It was a minor pain to type `exercism` everytime I have to fetch/submit, so I added an alias in my powershell.
```
Set-Alias e exercism
```
To further shorten keywords like `fetch` and `submit`; you can simply use `f` and `s`. Just type `exercism` / `e` to see the list of commands

With this alias, I can just type `e f javascript` and `e s hello-world.js`; saving a few keystrokes.

Check out [my powershell profile](https://github.com/davzoku/dotfiles/blob/master/Microsoft.PowerShell_profile.ps1) for more posh shortcuts!

## Install Exercism CLI

First, you will need [Chocolatey](https://github.com/chocolatey/choco), which is a command line application installer for Windows before proceeding with this guide.

1. Choco install the Exercism CLI
```
cinst exercism-io-cli
```

2. Configure your API key from [here](http://exercism.io/account/key)
```
exercism configure --key=YOUR_API_KEY
```

3. Change default directory if needed.
```
exercism configure --dir=C:\code\exercism
```

4. Fetch 1 exercise from exercism
```
exercism fetch javascript
```

5. Work on exercise; language-specific instructions using hello-world example:
    + [Bash](#bash-on-windows-machine)
    + [Erlang](#erlang)
    + [Go](#go)
    + [Haskell](#haskell)
    + [Java](#java)
	+ [Javascript](#javascript)
    + [PHP](#php)
    + [Powershell](#powershell)
    + [Python](#python)
    + [Ruby](#ruby)
    + [Rust](#rust)

6. Once done, submit to Exercism
```
exercism submit hello-world.js
```

## Bash on Windows
Exercism uses [bats](https://github.com/sstephenson/bats) for bash testing. If you are using the Linux Subsystem on Windows 10 like me, the bats does not work using the default installation. The following steps is a workaround that works.

1. git clone the bats repo
```
$ git clone https://github.com/sstephenson/bats.git
```
2. Follow the solution provided by [jonathandandries](https://github.com/sstephenson/bats/pull/234), which is not merged to master as of writing.
	+ Change this line in the `bin/bats` file; `../libexec/bats` to `$(dirname $0)/../libexec/bats "$@"`
3. Proceed with the install instructions as usual.
```
$ cd bats
$ ./install.sh /usr/local
```

*If you are using Mac or Linux, you should be fine without having to perform this workaround.*

**To run Bash test**

```
bats hello_world_test.sh
```

## Erlang

**To install Erlang**
```
cinst erlang
```

**To install testing framework**
```
cinst rebar3
```

**To run erl test**
```
rebar3 eunit
```

**To submit**
```
exercism submit src/hello_world.erl
```


## Go

**To run Go test**

+ Run `go test` in the exercise directory.

**To format Go code before submission (Otherwise, [Rikki](https://github.com/exercism/rikki) will pester you )**
```
gofmt -w hello-world.go
```

## Haskell
**To run hs test**
```
stack test
```

**To submit**
```
exercism submit src/lib.rs
```

## Java

**To run java test**
```
gradle test
```

**To submit**
```
exercism submit src/main/java/Greeter.java
```

## Javascript

**Install testing framework**

+ Install jasmine
```
npm install -g jasmine
```

**To run js test**

+ Run test
```
jasmine hello-world.spec.js
```

## PHP

**Install testing framework**

+ Install PHPunit with Composer globally
```
composer global require phpunit/phpunit
```

**To run php test**
```
phpunit hello-hello_world_test.php
```


## Powershell

**To run ps1 test**

+ Run `Invoke-Pester` in the exercise directory

## Python

**To run py test**

+ Run `python exercise_name_test.py` in the exercise directory.


## Ruby

**Install testing framework**

+ Install minitest
```
gem install minitest
```

**To run rb test**
```
ruby hello_world_test.rb
```

## Rust
**To run rs test**
```
cargo test
```

**To submit**
```
exercism submit src/lib.rs
```
