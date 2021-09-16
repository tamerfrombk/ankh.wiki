Ankh is a procedural programming language with an emphasis on simplicity.

We'll start our tour of the Ankh language by first looking at expressions and moving our way up to statements.

## Comments

Actually, before learning to write code in Ankh, let's learn how to document the code we'll be writing :) Comments in Ankh start with `#` token:

```
# here is a comment
```

Ankh does not have special syntax for block comments.

## Expressions

In Ankh, all expressions are one of the following types: `nil`, `number`, `string`, `boolean`, `array`, `dictionary`, and `lambda`. We'll discuss lambdas at the end of this section after introducing statements.

Let's start with the simplest of the expressions and work our way down to more complex expressions.

### Nil

In Ankh, `nil` is the keyword to represent the absence of a value. It's just like `null` in Javascript or Java. In Ankh, `nil` is its own type meaning that it cannot be compared or coerced to other types.

### Number

In Ankh, all numbers are represented as 64 bit IEEE-754 double precision floating point numbers. This means that Ankh does not differentiate between integers and floating point numbers when performing calculations. However, there are times where you want to ensure the number you have is an integer. To ensure that a number is an integer, use the built-in `int()` function. 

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

Note that Ankh doesn't have a character type like some other languages do; indexing a string just returns a singleton string.

String indexes must be integers and must be greater than zero and less than the string's length. You can obtain a string's length using the builtin `len` function.

### Boolean

Booleans are declared using the `true` and `false` keywords.

### Array

Arrays are analogous to the array type in JavaScript.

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

### Dictionary

Dictionaries are an implementation of hash tables; they are analogous to the object type in JavaScript. The caveat here is that the keys to dictionaries are required to be `string`s. 

```
let menu = {
    vanilla : 2.50,
    chocolate : 3.00
}
```

The above creates a dictionary with two entries describing ice cream flavors and their respective prices.

Dictionaries can be indexed using the [] operator:

```
let menu = {
    vanilla : 2.50,
    chocolate : 3.00
}

let priceOfChocolate = menu["chocolate"]
```

Since dictionaries can only have string keys, indexing a dictionary can only be done using an expression that evaluates to a string. If the key is not present in the dictionary, `nil` is returned.

You can obtain a dict's length using the builtin `len` function.

#### Expression Keys

Ankh also supports dictionary expression keys like JavaScript:

```
let menu = {
    ["van" + "illa"] = 3.50
}
```

Inflation is a bitch huh? :) More seriously, this creates a dictionary with the `"vanilla"` key in it.

While expression keys are powerful, they come with a few limitations. Violating any of these limitations is an error:

1. Expression keys are limited to one expression per key.
2. Expression keys must always evaluate to strings.

## Statements

Ankh is a statement oriented language. In Ankh, semicolons can optionally terminate a statement.

### Variable Declaration

We've seen the variable declaration syntax quite a bit already. As a refresher, variables are declared using the `let` or `export` keywords.

```
let a = 0
export MY_ENV="value"
```

`let` defines a new variable in the local scope and initializes it with the provided value. In Ankh, initializing a variable is mandatory. 

`export` variables are a little different. In addition to declaring the variable in the same manner as `let`, it puts the value of the variable into the program's environment. Note that assigning to an `export`ed environment does not change the exported value any further.

Speaking of assignments...

### Assignments

In Ankh, assignments are statements:

```
let a = "here i am"
a = 42

print(a) # this prints "42"
```

As you see, Ankh does not bind a variable to a type on declaration so types can be changed dynamically. 

Variables can be assigned to themselves like this:

```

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

### While

While loops execute while a condition is met:

```
let i = 0
while i < 2 {
    print(i)
    i = i + 1
}
```

### For

For loops look like this:

```
for let i = 0; i < 10; i = i + 1 {
    print(i)
}
```

The first statement after the `for` keyword is called the initializer. As the name suggests, it is initializing a variable name. The next statement is called the condition and it determines if the body of the loop will execute. The third and final statement is called the mutator and it is executed at the end of the for loop body.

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

It's important to note that the initializer statement, condition, and mutator are all optional in a for loop. In fact, the following code is legal and will cause an infinite loop:

```
for {
    print("i'm going to keep printing forever")
}
```

### Block

See that example of the while loop right before this section? The loop is enclosed in curly braces. In Ankh, curly braces can be used to open a brand new scope. These scopes are called blocks.

### Break

Sometimes, we want to break out of a loop early. A break statement performs very similarly 