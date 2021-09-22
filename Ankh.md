Ankh is an opinionated, strictly evaluated, procedural, scripting programming language with an emphasis on simplicity, reproducibility, and readability. Today's programming languages are ginormous beasts of antiquity with years of cruft baked into them as well as massive runtimes to support code execution, compiling, linking, package management, and more. These types of languages tend to accumulate bad syntax and are forced to stick with it in fear of breaking things. New languages are freed from these concerns and can learn lessons from their ancestors. Each new language thinks it has its design right and Ankh is no exception :) 

I believe Ankh is on the right track because it very strictly adheres to one policy: internal consistency. A strong internal consistency in the language means a simpler language and all of the benefits (and drawbacks) of that. Ankh attempts to balance the following while adhering to internal consistency of its language rules:

1. syntax complexity - fewer lexemes and production rules generally means a simpler scanner and parser. This is a nicety for the poor developer that has to implement the language as well as being a smaller language :)
2. semantic complexity - having fewer semantic rules that apply to as many productions as possible. This keeps the learning curve low.
3. syntactic sugar - these are "nice to haves" that offer users more convenience at the cost of adding semantic complexity. For example, including a `while` loop and `for` loop instead of just using `for`. Sometimes, it's just easier to read a `while` loop.
4. principle of least surprise - once you learn one of Ankh's rules, it's easy to follow the logic to learn another.
5. strong error reporting - Ankh tries to get you back and running quickly by being as precise as possible to what went wrong.

In order to achieve these goals, Ankh borrows features from many languages like C, Javascript, and Python while adding some new ideas into the mix.

To get a feeling of what writing Ankh would be like, have a look at some of [the examples](https://github.com/tamerfrombk/ankh/tree/master/examples).

Here's a freebie example:

```
#!/usr/bin/env anksh

# if we find whitespace, then we got passed a sentence, not a word
fn isWord(str) {
    let n = len(str)
    if n < 2 {
        return false;
    }

    while n > 0 {
        if str[n - 1] == " " {
            return false
        }
        --n
    }

    return true
}

fn toPigLatin(word) {
    if isWord(word) {
        return word[1:] + word[0]
    }

    return nil
}

let words = ["foo", "bar", "baz"]
for let i = 0; i < len(words); ++i {
    print(toPigLatin(words[i]))
}
```

The above script will print the pig latin form of the words "foo", "bar", and "baz".

We'll start our tour of the Ankh language by first looking at expressions and moving our way up to statements. 

## Comments

Actually, before learning to write code in Ankh, let's learn how to document the code we'll be writing :) Comments in Ankh start with `#` token:

```
# here is a comment
```

Ankh does not have special syntax for block comments.

## Arithmetic

Ankh supports the following operators for arithmetic which follow PEMDAS: `+`, `-`, `*`, `/`.

All of the operators, with the exception of `+` work exclusively with `number`s and return the newly evaluated result. `+` can also be used to concatenate `string`s as well as add two `number`s together. Both operands must be the same legal type.

```
1 + 1 # prints 2
2 + 3.5 # prints 5.5
"a" + " walrus" # prints "a walrus"
"a' + 1 # compile error
```

## Comparison

Ankh also supports the following comparison operators: `<`, `<=`, `>`, `>=`. These operators work for `number`s and `string`s and return a `bool` result; both operands must be the same legal type. For `number`s, the comparison operators work as expected. For `string`s, they are lexicographically compared.

```
1 < 1 # false
1 <= 1 # true
"foo" < "bar" # false
"foo" < 42 # compile error
```

## Equality

Ankh also has `==` and `!=` operators to check for the equality and lack thereof between two expressions. These operators are defined for `number`, `string`, `bool`, and `nil` and return a `bool` after being evaluated; both operands must be the same legal type.

```
1 == 1 # true
1 != 1 # false
"abc" == "def" # false
true == true # true
true == 42 # compile error
nil == nil # true
nil == "" # compile error
```

The last case there is a little interesting: `nil` is its own type and it cannot be compared to any other type.

## Logical

Ankh has the following logical operators: `&&`, `||`, `!`. These operators only work on `bool`s and will return a `bool`; both operands must be `bool`s. 

Note that _unlike_ most other languages, Ankh does _not_ short circuit the evaluation of these operators.

So `&&` and `||` will evaluate __both__ expressions before deducing a result. `&&` is a boolean AND operation and `||` is a boolean OR operation. `!` inverts the result of a boolean.

```
true && true # true
true && false # false
true || false # true
false || false # false
!false # true
!(1 == 1) # false
```

## Expressions

In Ankh, all expressions are one of the following types: `nil`, `number`, `string`, `boolean`, `array`, `dictionary`, and `lambda`. We'll discuss lambdas at the end of this section after introducing statements.

Let's start with the simplest of the expressions and work our way down to more complex expressions.

### Nil

In Ankh, `nil` is the keyword to represent the absence of a value. It's just like `null` in Javascript or Java. In Ankh, `nil` is its own type meaning that it cannot be coerced to other types.

### Number

In Ankh, all numbers are represented as 64 bit IEEE-754 double precision floating point numbers. This means that Ankh does not differentiate between integers and floating point numbers when performing calculations. However, there are times (like array indexing) where you want to ensure the number you have is an integer. To ensure that a number is an integer, use the built-in [`int()`](https://github.com/tamerfrombk/ankh/wiki/Ankh:-Built-In-Functions#int) function. 

```
let pi = 3.14

let three = int(pi) # contains the number 3
```

### String

Strings are the bread and butter type of Ankh. They're denoted by double quotes:

```
let name = "Tamer"
```

Strings can be concatenated using operator(+):

```
let foo = "foo"
let bar = "bar"
let foobar = foo + bar # "foobar"
```

They can also be indexed using the [] operator:

```
let name = "Jones"
let n = name[2]
```

Note that Ankh doesn't have a character type like some other languages do: indexing a string just returns a singleton string.

String indexes must be integers and must be greater than zero and less than the string's length. You can obtain a string's length using the builtin [`len`](https://github.com/tamerfrombk/ankh/wiki/Ankh:-Built-In-Functions#len) function.

### Boolean

Booleans are declared using the `true` and `false` keywords. Note that Ankh does not implicitly convert booleans to integers like other languages do. To get the integer value of a boolean, use the [`int`](https://github.com/tamerfrombk/ankh/wiki/Ankh:-Built-In-Functions#int) function.

### Array

Arrays are analogous to the array type in JavaScript:

Declare an array with two elements: 1 and 2

```
[1, 2]
```

Declare an array with a single element

```
["foo"]
```

Declare an empty array

```
[]
```

Array elements can be indexed with the [] operator:
```
let groceryList = ["milk", "eggs", "bread"]

let milk = groceryList[0]
```

Array indexes must be integers that are greater than or equal to zero and less than the length of that array. You can obtain an array's length using the builtin `len` function.

Note that arrays are heterogeneous in Ankh; that is, they can hold elements of different types. To append to an array, use the [`append()`](https://github.com/tamerfrombk/ankh/wiki/Ankh:-Built-In-Functions#append) function.

#### Slices

Pythonic slices are available in Ankh. These allow you to create sub arrays (or slices) of another array.

Here's an example:

```
let evenNumbers = [2, 4, 6, 8]
let firstTwo = evenNumbers[0:2]
```

This snippet creates a 4 element array and extracts the first two elements of it into another array. Note that the `0` is optional and can be left out:

```
let firstTwo = evenNumbers[:2]
```

Similarly, the index after the colon can be left out. This defaults to the size of the indexed array:

```
let lastTwo = evenNumbers[2:]
```

Leaving both indexes out creates a full copy of the original array:

```
let allOfThem = evenNumbers[:]
```

Slice indexes can be expressions that evaluate to positive integers:

```
let firstTwo = evenNumbers[: 1 + 1] # same as above
```

If an index is out of bounds or not an integer, the interpreter will report this error.

Slices also work on strings:

```
let myString = "here i am"
let here = myString[0:4]
```

### Dictionary

Dictionaries are an implementation of hash tables; they are analogous to the object type in JavaScript.

```
let menu = {
    vanilla : 2.50,
    chocolate : 3.00
}
```

The above creates a dictionary with two entries describing ice cream flavors and their respective prices. Note that dictionary keys must be strings.

Elements in a dictionary can be indexed by their key using the [] operator.

```
let menu = {
    vanilla : 2.50,
    chocolate : 3.00
}

let priceOfChocolate = menu["chocolate"]
```

Since dictionaries can only have string keys, indexing a dictionary can only be done using an expression that evaluates to a string. If the key is not present in the dictionary, `nil` is returned. The values in dictionaries can be any expression including other dictionaries.

You can obtain a list of the dictionary's keys using the builtin [`keys()`](https://github.com/tamerfrombk/ankh/wiki/Ankh:-Built-In-Functions#keys) function.

What happens if you need to use a key with a space in it? That won't work with the above syntax since the parser will expect a `:` after the first key token, not another key token. Enter expression keys...

#### Expression Keys

Ankh also supports dictionary expression keys that are analogous to JavaScript:

```
let menu = {
    ["van" + "illa"] = 3.50
}
```

Inflation is a bitch huh? :) More seriously, this creates a dictionary with the `"vanilla"` key in it.

We can use expression keys to dynamically generate keys inside of a dictionary or to create keys that have spaces in their name.

While expression keys are powerful, they come with a few limitations. Violating any of these limitations is an error:

1. Expression keys are limited to one expression per key.
2. Expression keys must always evaluate to strings since dictionaries can only hold string keys.

#### Commands

Command expressions allow you to invoke shell commands on the underlying shell. These expressions will synchronously evaluate to the entirety of the command's output to `stdout` as a `string`. Here's the syntax:

```
let hello = $(echo hello)
```

Here is what's happening in this snippet:

1. The command `echo hello` is invoked through the underlying shell which prints `hello` to `stdout`.
2. The contents of `stdout` (`hello`) is assigned to the variable `hello`.

This means that piping and redirection are also supported:

```
let jello = $(echo hello 2>/dev/null | tr -s "h" "j")
```

## Statements

Ankh is a statement oriented language. In Ankh, semicolons can optionally terminate a statement. There are a few edge cases where a semicolon is required however. I'll point them out as necessary.

### Variable Declaration

We've seen the variable declaration syntax quite a bit already. As a refresher, variables are declared using the `let` keyword.

```
let a = 0
```

`let` defines a new variable in the local scope and initializes it with the provided value. In Ankh, initializing a variable is mandatory. If you don't have a value to initialize yet, set the variable to `nil`. 

Ankh also supports `export` declarations:

```
export MY_ENV_VAR="abc"
```

`export` variables are a little different. In addition to declaring the variable in the same manner as `let`, it puts the value of the variable into the program's environment. In this case, the program's environment would have the variable `MY_ENV_VAR` added with the value of `abc`. Note that assigning to an `export`ed environment does not change the exported value any further.

Speaking of assignments...

### Assignments

In Ankh, assignments are statements:

```
let a = "here i am"
a = 42

print(a) # this prints "42"
```

As you see, Ankh does not bind a variable to a type on declaration so types can be changed dynamically. 

Variables that are assigned to themselves (e.g. `i = i + 1`) will simply mutate that variable.

Because assignments are statements, they do not evaluate to a value so the following is illegal in Ankh (unlike C for example):

```
let b = nil
let a = b = 2 # illegal
```

### If/Else

If/Else statements allow you to make a decision in Ankh. Note that the `else` is optional. Each condition must evaluate to a boolean.

```
if 2 + 2 == 4 {
    print("math works!")
} else {
    print("uh oh")
}
```

If statements can be chained to create multiple branches:

```
let n = 0
if n == 1 {
    # something
} else if n == 2 {
    # something else
} else if n == 3 {
   # yet something else
} else {
   # catch all
}
```

If statements _always_ require curly braces.

### While

While loops execute while a condition is met:

```
let i = 0
while i < 2 {
    print(i)
    i = i + 1
}
```

While statements _always_ require curly braces.

### For

For loops look like this:

```
for let i = 0; i < 10; i = i + 1 {
    print(i)
}
```

The first statement after the `for` keyword is called the initializer. As the name suggests, it is initializing a variable name. The next statement is called the condition and it determines if the body of the loop will execute. The third and final statement is called the mutator and it is executed at the end of the for loop body. Semicolons must terminate each of these statements in a `for` loop.

To really drive home the point, here's the above for loop expressed as a while loop:

```
{
    let i = 0
    while i < 10 {
        print(i)
        i = i + 1
    }
}
```

It's important to note that the initializer statement, condition, and mutator are all optional in a for loop. In fact, the following code is legal and is how you implement an infinite loop:

```
for {
    print("i'm going to keep printing forever")
}
```

For statements _always_ require curly braces.

### Block

See that example of the while loop right before this section? The loop is enclosed in curly braces. In Ankh, curly braces can be used to open a brand new scope. These scopes are called blocks and blocks can be created dynamically. This is useful when we want to quickly contain the static scope of a variable. To see what we mean, let's revisit the code snippit from the for loop explanation above with a small change:

```
{
    let i = 0
    while i < 10 {
        print(i)
        i = i + 1
    }
}
print(i) # error
```

See how `i` is initialized inside of the scope? This prevents `i` from being used once the scope exits. The `print` statement there will cause a compile time error.

Compare that code snippet to this:

```
let i = 0
{
    
    while i < 10 {
        print(i)
        i = i + 1
    }
}
print(i) # prints 10
```

Here, `i` was declared outside the block and is therefore accessible outside of it.

### Range For (Not Yet Implemented)

Range for loops are a pretty common language feature that allows us to iterate over containers more easily:

```
let myArray = [1,2,3]
for n : myArray {
    print(n)
}
```
Of course, this is just syntactic sugar for the following:

```
for let i = 0; i < len(myArray); ++i {
    let n = myArray[i]
    print(n)
}
```

### Break

Sometimes, we want to break out of a loop early. A break statement performs very similarly to its C language counterpart:

```
let i = 0
while true {
    if i == 2 {
        break
    }
    i = i + 1
}
```

### Increment/Decrement

We've been writing `i = i + 1` a few times now to increment a variable. It turns out that incrementing and decrementing is so common, Ankh created a convenience syntax for it: `++i` to increment i. To decrement `i`, the syntax would be `--i`. Note that _unlike_ C, Ankh insists operator(++)/operator(--) remain as prefixes. Also _unlike_ C, these operations are statements so something like this is illegal in Ankh:

```
let i = 0
while ++i < 2 {

}
```

### Compound Assignment

Similar to increment/decrement, Ankh supports the following 4 operators: `+=`, `-=`, `*=`, `/=`. For example:

```
let i = 0
i += 1 # is now equal to 1
```

### Functions

Ankh is a procedural programming language so we need some way of writing procedures. Here's the syntax:

```
fn add(a, b) {
    return a + b
}
```

In Ankh, functions are declared with the `fn` keyword. `add` is the name of the function and `a` and `b` are the functions parameters. Note that function overloading is not (yet) supported in Ankh so each function must have a unique name.

See the `return` statement there? That allows the function to return the value of adding the two parameters.

In Ankh, the `return` keyword is not required. If a return is not present, the function will simply return `nil` when it is called.

### Lambdas

Lambdas are just like function declarations but they have two differences:

1. Lambdas are anonymous -- they literally don't have a name
2. Lambdas are expressions -- they can appear anywhere an expression can.

Here is an example of one:

```
let sum = fn (a, b) {
    return a + b
}

let value = sum(1, 1) # value == 2
```

In this example, we're creating a lambda taking two parameters and assigning it to `sum`. `sum` can now be called like a function. 

Lambdas are very useful for callbacks for example:

```
fn forEach(container, callback) {
    for elem : container {
        callback(elem)
    }
}

let ingredients = ["milk", "eggs", "flour"]

forEach(ingredients, print) 
```

The above snippet defines a function `forEach` that calls the `callback` on each element of the container. Here, we're invoking the builtin [`print()`](https://github.com/tamerfrombk/ankh/wiki/Ankh:-Built-In-Functions#print) function on each element. This essentially implements the builtin [`forEach()`](https://github.com/tamerfrombk/ankh/wiki/Ankh:-Built-In-Functions#forEach) function.

Note how the syntax reflects how close lambdas and function definitions really are.

## Value Semantics

In Ankh, the following types are passed into new scopes by value:

* `number`
* `string`
* `bool`

The rest are passed in via reference.