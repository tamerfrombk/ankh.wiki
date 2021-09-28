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
* Description: casts the supplied argument into a 64 bit signed integer `number`. If the argument supplied is a floating point, the argument is essentially `floor`ed. If the argument is a boolean, `true` evaluates to a `1` and `false` to a `0`.

#### append

* Signature: `append(container, value)`
* Arguments:
    - `container: string | array`
    - `value:    any`
* Returns:
    - the newly updated `container` 
* Description: appends the `value` to the `container`. If the container is a string, [`str()`](#str) is called and the result of that call is appended to the string. If the container is an array, the element is simply added to the end of the array.

#### str

* Signature: `str(value)`
* Arguments:
    - `value:    any`
* Returns:
    - the string representation of the value
* Description: stringifies the value and returns the result of that

#### keys

* Signature: `keys(dict)`
* Arguments:
    - `dict:    dict`
* Returns:
    - the keys of the supplied dictionary as an array
* Description: collects the keys of the supplied dictionary as an array

#### export

* Signature: `export(name, value)`
* Arguments:
    - `name:    string`
    - `value:   any`
* Returns:
    - true if the value was exported and false otherwise
* Description: adds `name` as an environment variable within the current process' environment. The `value` can be anything as `export` internally calls `str()`.

#### forEach

UNIMPLEMENTED

* Signature: `forEach(container, callback)`
* Arguments:
    - `container:    dict|string|array`
    - `callback`:    callable`
* Returns:
    - `nil`
* Description: applies the callback for each element in the container. For `strings` and `arrays`, the supplied callback must be unary. For `dict`s, the callback must be binary.