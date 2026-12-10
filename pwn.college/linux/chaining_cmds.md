### Chaining
* semicolon: echo COLLEGE > pwn; cat pwn
* && operator allows you to run a second command only if the first command succeeds
* || operator allows you to run a second command only if the first command fail

### Shell Scripts
* by convention, shell scripts are frequently named with a sh suffix
* can run the shell script using bash or giving it executable permission
* if the program file starts with the characters #! (often termed a "shebang"), Linux treats the file as an interpreted program, and the contents of the rest of the line as the path to the interpreter. It then invokes the interpreter with the path to the program file as its only argument.
  - #!/bin/bash for bash scripts
  - #!/usr/bin/python3 for Python scripts
  - #!/bin/sh for POSIX shell scripts --- this is a more primitive predecessor to bash with fewer features, but more compatibility to non-Linux systems!

### Scripting with arguments
* $1 contains the first argument ("hello")
* $2 contains the second argument ("world")
* $3 would contain the third argument (if there had been one)

### Scripting with conditionals 
* In bash, you can use if statements to make decisions:
  - if [ "$1" == "ping" ]
  - then
  - echo "pong"
  - else
  - echo "something"
  - fi
* you must have spaces after if, after [, and before ]
* if, then, and fi must all be on different lines (or separated by semicolons)
* instead of endif or end or something like that, the terminator of the if statement is fi (if backwards)
