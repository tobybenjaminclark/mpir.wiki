
# `do`/`on` Notation
In [MPIR](https://github.com/tobybenjaminclark/mpir), the  Do/On (Doon!) Notation facilitates <u>conditional actions</u> based on **pattern matching the return value of a function**, eliminating the need for an intermediate variable. The syntax involves using the `do` keyword for the function call and the `on` keyword followed by a literal to match the result. 
This is called using the `do` and `on` keywords.

1. `do` **`function`** is used to call the desired function.
2. `on` **`literal`** `→` is used to match the result against a literal.

The following is an example of a `do`/`on` implementation. If the returned value of the `function call` is `True`, then 'result was True' is shown to the console. If the returned value of the `function call` is `False` then 'result was False' is shown.
>    **do** `function call`<br>
     **on** `True` → `show` "result was True"<br>
     **on** `False` → `show` "result was False"

[MPIR](https://github.com/tobybenjaminclark/mpir) offers the `do`/`on` syntax, to encourage the implementation and catching of maintainable error codes in functions. This can be seen as a streamlined alternative to the following code, which uses traditional `if`/`else` syntax. 

>    `type` `variable` = `function call`<br>
     `if` `variable` == `True`:  `show` "result was True"<br>
     `if` `variable` == `True`:  `show` "result was False"


# `funcdef` Notation
In [MPIR](https://github.com/tobybenjaminclark/mpir), the `typedef` keyword is used to define a new type/type alias. Any type declaration, must have a `base type`, which can be viewed as a **building block for a more complex type**. One of MPIRs founding principles is `type refinement`, which won't be covered in this section, but will be applied using a `typedef`.

### Function Declarations/Headers

---
To define a `function header`, which defines the general use of a function, the following syntax can be used. The name of the function, and it's parameters are defined, with types defined after, following the sequential ordering of the previous declaration.
 

> `funcdef` `function name` `parameter/s` `::` `input type/s` →  `output type\s`<br>
  `...` 

### Function Definitions

---
To define a `function definition`, which is what the function actually does, there are a variety of approaches to be used. [MPIR](https://github.com/tobybenjaminclark/mpir) facilitates the definition of a functions body through the following techniques.

* Pattern Matching
* Imperative Definition

##### Function Definition using <u>Pattern Matching</u>
To define a functions body using **pattern matching** the following syntax can be used. 


> `...`<br>
> `funcdef` `function name` `parameters` `=` `returned expression`

i.e.

> `funcdef` `multiply` `x y` `::` `Int`, `Int` →  `Int`<br>
> `funcdef` `multiply` `0`, `0` `=` `0`<br>
> `funcdef` `multiply` `x`, `y` `=` `x * y`


# `typedef` Notation
In [MPIR](https://github.com/tobybenjaminclark/mpir), the `typedef` keyword is used to define a new type/type alias. Any type declaration, must have a `base type`, which can be viewed as a **building block for a more complex type**. One of MPIRs founding principles is `type refinement`, which won't be covered in this section, but will be applied using a `typedef`.

### Type Alias Declarations & Definitions

---
To define a `type alias`, which can be seen as **declaring a new name for an existing type**, the following syntax can be used.

> `typedef` `type name` `parameter/s` `::` `base type`<br>
  `typedef` `parameter` `:` `base type`

This is an example declaration of a new type `Integer`, which acts as an **alias** to the primitive/base type `Int`, with no additional refinement.

> `typedef` `Integer` `i` `::` `Int`<br>
  `typedef` `i` `:` `Int`

### Type Refinement Declarations & Definitions

---
To define a `type refinement`, which can be seen as **declaring a new type, as a set of constraints on another type**, the optional refinement clause of the `typedef` declaration can be used, this can be seen in the following syntax.

>   `typedef` `type name` `parameter/s` :: `base type`<br>
    `typedef` `parameter` : `base type` `{` `refinement` `}`

This is an example declaration of a new type `PositiveInteger`, which uses the base type `Int`, with a **refinement** that all values of `i` must be greater than zero, hence all values of `i` must be positive.

Refinements on types are expressed using `propositional`/`predicate` notation, more about this can be seen under the type refinement section. **Type Refinement is a powerful tool**, that can and should be used to express complex data types for enhanced code validation.

> `typedef` `PositiveInteger` `i` `::` `Int`<br>
  `typedef` `i` `:` `Int` `{` `∀i : i > 0` `}`