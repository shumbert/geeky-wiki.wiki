install tarsnap
create key
tarsnap.conf

install tarsnapper


globbing
ls *.[co] # filenames ending with c or o
ls *.[^c] # filenames not ending with c
ls *.[^oh] # filenames neither ending with c or o

ls -d ^*.c # filenames not ending with c
ls -d ^*.* # filenames do not contain a .
ls -d ^Makefile # filename is not Makefile
ls -d *.^c # filenames contain a . but do not end with c

ls run<200-300> # matches a range of integers

ls (foo|bar).* # Grouping
ls *.(c|o|pro) # Grouping as well

Also, the string **/ forces a recursive search of subdirectories:
ls **/*bar
ls **/f*

Patterns
ls *(/) # matches directories
ls *(@) # matches symbolic links
ls *(x) # matches files executable by you
ls *(X) # matches files executable by others
ls *(W) # matches files writable by world
ls *(W^@) # matches files writable by world except symbolic links

ls *(.) # matches plain files
ls *(p) # matches pipes
ls *(U) # matches files owned by you
ls *(^U) # matches files not owned by you
ls *(s) # matches suid files

ls -dF **/*(/)
ls -dF **/*(x)
ls -dF **/*(X)


`.zshenv' is sourced on all invocations of the shell, unless the -f option is set. It should contain commands to set the command search path, plus other important environment variables. `.zshenv' should not contain commands that produce output or assume the shell is attached to a tty.

`.zshrc' is sourced in interactive shells. It should contain commands to set up aliases, functions, options, key bindings, etc. 

Note that aliases are expanded when the function definition is parsed, not when the function is executed. Therefore, in general you must define aliases before functions. 

In zsh, you can put the line on the buffer stack, using ESC-Q, and type some other commands. The next time a prompt is printed, the gcc line will be popped off the stack and put in the editing buffer automatically; you can then enter the proper library name and press return (or, ESC-Q again and look for some other libraries whose names you forgot). 

