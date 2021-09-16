Ankh is a procedural programming language with an emphasis on simplicity.

We'll start our tour of the Ankh language by first looking at expressions and moving our way up to statements.

## Expressions

In Ankh, all expressions are one of the following types: `number`, `string`, `boolean`, `lambda`, `array`, `dictionary`, and `nil`.

### Number

In Ankh, all numbers are 64 bit IEEE-754 double precision floating point numbers. To ensure that a number is an integer, use the built-in `int()` function:

```
let pi = 3.14

let three = int(pi) # contains the number 3
```

### String

Strings are the bread and butter of Ankh. They're denoted by double quotes:

```
let name = "Tamer"
```

Strings can be concatenated using operator(+):

```
let foo = "foo"
let bar = "bar"
let foobar = foo + bar
```

They can also be indexed using the [] operator:

```
let name = "Jones"
let n = name[2]
```

Note that Ankh doesn't have a character type like some other languages do; indexing a string just returns a singleton string.

String indexes must be integers and must be greater than zero and less than the string's length. You can obtain a string's length using the builtin `len` function.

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
