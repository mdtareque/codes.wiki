This page contains various compiler warnings, error messages and runtime errors. Few are trivial and seen by almost everyone once in their lifetime, whereas few are rear, not seen before by an avg programmer.

<!-- 
switch case
scanf
printf
 -->

<!-- 
stack smashing 
large memory
 -->



### Assembly and intermediate code 

Get readable assembly code

    $ gcc -g -c void1.c
    $ objdump  -d -M intel -S void1.o

get assembly code

    $ gcc -S file.c

get precossed output

    $ gcc -E void1.c > void1.prep

get all #defines

    $ gcc -dM -E  - < /dev/null


sscanf can't be passed cpp string, it needs a char array of char pointer

