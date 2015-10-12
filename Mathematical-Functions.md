The basic syntax for functions is prefix notation just like in common LISP.

**Function:** Add

Syntax: `(+ <param 1> <param 2> ... <param n>)`

Description: Add takes any number of arguments and adds them together.


**Function:** Subtract

Syntax: `(- <param 1> <param 2> ... <param n>)`

Description: Subtract takes any number of arguments and subtracts the arguments following the first argument from the first argument. This function can be thought of as doing the following written in mathematical syntax instead of the language's true syntax:

             arg-1 - (arg-2 + arg-3 + ... + arg-n)


**Function:** Multiply

Syntax: `(* <param 1> <param 2> ... <param n>)`

Description: Multiply takes any number of arguments and Multiplies them together.


**Function:** Divide

Syntax: `(/ <param 1> <param 2> ... <param n>)`

Description: Divide takes any number of arguments and divides the preceding argument by the argument that follows. Division occurs as follows using typical mathematical syntax with parentheses to denote order of operations not actual syntax.

`((((arg-1 / arg-2) / arg-3) ... ) arg-n)`

Therefore a function call with its corresponding output is as follows:

`(/ 16 4 2)`

`-> 2`

