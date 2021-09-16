Welcome to the ankh wiki!

Ankh is a procedural programming language with an emphasis on simplicity.

We'll start our tour of the Ankh language by first looking at expressions and moving our way up to statements.

### Expressions

In Ankh, all expressions are one of the following types: `number`, `string`, `array`, `boolean`, `dictionary`, and `nil`.

#### Array

Arrays are a linear, contiguous container expression analogous to the array type in JavaScript.

```
[1, 2]
```

The above creates an array with two elements: the `number`s `1` and `2`. Arrays can also be empty; those can be created by leaving out the inner elements.

#### Dictionary

Dictionaries are essentially an implementation of hash tables; they are analogous to the object type in JavaScript. The caveat here is that the keys to dictionaries are required to be `string`s. 

```
let menu = {
    "vanilla" : 2.50,
    "chocolate" : 3.00
}
```

The above creates a dictionary with two entries describing ice cream flavors and their respective prices.
