### keyboard navigation for commandline

* <kbd>Ctrl</kbd> + <kbd>A</kbd>       Goto start of command line  
* <kbd>Ctrl</kbd> + <kbd>E</kbd>       Goto end of command line  
* <kbd>Esc</kbd> + <kbd>.</kbd>        Put last parameter of previous command  
* <kbd>Ctrl</kbd> + <kbd>R</kbd>       Reverse history search
* <kbd>Alt</kbd> + <kbd>f</kbd>        Jump forward one word
* <kbd>Alt</kbd> + <kbd>b</kbd>        Jump backward one word
* <kbd>Ctrl</kbd> + <kbd>f</kbd>        Jump forward one character
* <kbd>Ctrl</kbd> + <kbd>b</kbd>        Jump backward one character
* <kbd>Ctrl</kbd> + <kbd>u</kbd>        Delete till start of line
* <kbd>Ctrl</kbd> + <kbd>k</kbd>        Delete till end of line

GetLast command

    $ type gl
    gl is a function
    gl () 
    { 
        fc -ln "$1" "$1" | sed '1s/^[[:space:]]*//'
    }

### Shell Brace expansion

    $ FILE="example.tar.gz"
    $ echo "${FILE%%.*}"
    example
    $ echo "${FILE%.*}"
    example.tar
    $ echo "${FILE#*.}"
    tar.gz
    $ echo "${FILE##*.}"
    gz
