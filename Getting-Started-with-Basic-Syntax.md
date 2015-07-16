The basic syntax and semantics of Bike should be fairly familiar to anyone used to a common scripting language, like Python, JavaScript, Ruby, or CoffeeScript. For instance, here is a normal Hello World program:

    println("Hello, world!")
           
Here's a short explanation of the program:

1. Functions are called with parenthesis. `println` prints the argument with a newline at the end, and then returns it. `print`, the other output function that is built into Bike, does the same thing, without adding that newline.
2. Strings can use single or double quotes, but double quotes are encouraged.
3. Semicolons are not necessary.

Here's another simple example, exhibiting simple control-flow and number manipulation:

    if 1 < 2 {
      println("Good!")
    }
    if 0 is 1 {
      println("This should not be!")
    } else {
      println("Yes!")
    }
    println("Yay!") if 1 is 1.0
    unless 1 is 0 {
      println("Good!")
    }
    println("Bad!") unless 0 is 0

Yes, if and unless are infix as well! The operators are as follows:


| operator | meaning |
-----------|-------
|  `.` | Access class or Algebraic Datatype property |
|  `*` | Multiply |
|  `/` | Divide |
|  `+` | Add |
|  `-` | Subtr |act
|  `%` | Modulo |
|  `>` | Greater |
| `>=` | Greater-o |r-Equal
|  `<` | Less |
| `<=` | Less-o |r-Equal
|  `is` | Equal |
| `isnt` | Not Eq |ual
| `and` | Boolean A |nd
|  `or` | Boolean Or |
|  `,` | Comma (not technically an operator) |
| `|>` | Pipe expression |
| `=` | Assign |
| `not` | Boolean Not |