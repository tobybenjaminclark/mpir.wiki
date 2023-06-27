### What is a Type?
Types refer to the **categorisation** or **category of data**. This determines the operations that can be applied to the data, and the memory needed to store it. Most languages have in-built types such as `int`, `bool`, `char` and `float`. Furthermore some languages support 'object' types, such as Java & Python, which allows for more structured storing of data. MPIR aims to extend the default type system, allowing for refinement types, which are explained below.

### What is a Refinement Type?
Refinement types are a powerful extension to a programming language's type system that **allow developers to specify more precise rules** on the values that variables can hold. This is done by specifying a `ruleset` (set of boolean constraints) on the chosen type. This allows us to statically (at compile-time) evaluate for a wider range of errors, and provide stronger assurance regarding correctness.

A Refinement Type System allows developers to refine `primary data types` by imposing constraints such as `ranges`, `inequalities`, `patterns`, or `complex logical conditions`. Using this system, developer's are able to reason about the programs behaviour, resulting in **improved program reliability**, **safety** and **correctness** which will be carried to the target language.

### Example Usage of a Refinement Type
One example of how a Refinement Type can be useful in real-world programming is in the **development of password validation**. You can sub-type the `string` data-type to `password-string` and **enforce further rules to ensure high-quality passwords**, these could be validating the length, e.g. `(length of password-string) > 7` or even checking the string contains a special character e.g. `password-string has special character`.

MPIR builds on top of the regular refinement-type systems using **anonymous-refinement-types** which can be **declared on an ad-hoc basis to verify parameterised variables** without having to use `if/else` boiler-plate at the top of functions. The MPIR compiler statically checks most calls, however runtime checks are automatically generated in the target language, making it useful when reading to/from files.