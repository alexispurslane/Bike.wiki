## Control structures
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

Yes, if and unless are infix as well! Another thing to note, is that everything in Bike is an expression, including function, class, and package definitions.
The operators are as follows:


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

## Booleans
Now, in Bike, like in Ruby, everything is truthy except `false` and `nil`, including the `true` boolean variable.
The operator precedence for boolean `or`, `and`, and `not` are the same as in any mainstream language, so you will not find any surprises there. What may be slightly harder to swallow, is that the `==` operator has been replaced by the `is` operator, and `!=` has been changed to `isnt`. This may initially cause some confusing errors, but once you get used to it, you will find it rather nice. Parenthesis work as expected as well, so no surprises there either.
## Numbers and The REPL
Numbers work exactly like any other language, except for the slight problem that scientific notation is not supported. This shouldn't be much of a problem, however, because that feature is rarely used in programming applications, besides science. Some (useless) examples:

    Importing Wheels...
    
    Bike Programming Language REPL
    (Type :help for help, and :exit to exit)
    (See LICENSE.md for licensing information)
    By Christopher Dumas in 2014
    [1] >> 1 + 1
    <= 2 
    [1] >> 2 * 8
    <= 16 
    [2] >> (1 + 1) * 9
    <= 18 :: Number
    [3] >> 7 % 4
    <= 3
    [4] >> 4 / 2
    <= 2

This was also your first look at the `bike` REPL. Quite nice, eh? In fact, here is the `:help` command output:

      :help            - This help
      :exit            - To exit from the REPL
      :lexer           - To have your input lexed only, but not interpreted
      :parser          - To have your input parsed only, but not interpreted
      :history         - List history
      :clear           - Clear Screen (also CTRL-L)
      :debug           - Sets Debug mode (For language contributors only)
      :save_history    - Saves history to repl file.

## Array
Arrays in Bike are very straight forward:

    [1, 2, 3]

Arrays have a length property:

    [1, 2, 3].length #=> 3

But here's where stuff gets interesting:

    [1, 2, 3] * 8 #=> [1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3]
    [1, 2, 3, 4, 5, 6] / 3 #=> [[1, 2, 3], [4, 5, 6]]
    [1, 2, 3] + [1, 2, 3] #=> [1, 2, 3, 1, 2, 3]
    [1, 1, 2, 3] - 1 #=> [1, 2, 3]

You can use *math* operators on *arrays*! Well, isn't that a breath of fresh air? It's super-duper convenient, I can tell you!

**NOTE**: The array minus operator in both strings and arrays only removes the **first** occurrence of a pattern.

## Strings
A string is an array of characters. These characters are encoded using ASCII. Some examples:

    "Hello, world!"
    'Hello, city!'
    'h'
    'e'
    'l'
    'l'
    'o'

Strings in bike are even more interesting, though, because they can be applied to with the mathematical operators! Look:
    
    [1] >> "1" * 7
    <= "1111111"
    [1] >> "Hello" / 3
    <= ["Hel", "lo"]
    [2] >> "Hello, world!" / 3
    <= ["Hel", "lo,", " wo", "rld", "!"]
    [3] >> "f" + "oo"
    <= "foo" 
    [4] >> "foo" - "oo"
    <= "f" 

This makes common string operations very nice and quick to do. Also, the array access operator and length property work too.