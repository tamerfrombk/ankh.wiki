Welcome to the Ankh built in function documentation. 

These functions must be called with the _exact_ number of arguments, in the correct order, and each argument must be the correct type. If any of these conditions aren't met, the interpreter will panic and exit with a failure code.

#### print

* Signature: `print(s)`
* Arguments:
    - `s: string`
* Returns:
    - `nil`
* Description: prints the supplied argument to `stdout`

#### exit

* Signature: `exit(code)`
* Arguments:
    - `code: number`
* Returns:
    - `nil`
* Description: exits the program with the supplied code

#### int

* Signature: `int(arg)`
* Arguments:
    - `arg: number | bool`
* Returns:
    - the number 
* Description: prints the supplied argument to `stdout`
