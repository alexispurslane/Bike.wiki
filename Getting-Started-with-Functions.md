## What are Functions in Bike?
Functions (or procedures) are sections of code that can be called later. They often take values when they are called and return a value. Functions in Bike can be defined in many ways:

    def foo { 1 }
    def foo = 1
    def foo () = 1 # Inside the parenthesis, you can specify function arguments
    def foo () { 1 }

The `def <stuff...> = <stuff...>` form only allows one expression in a function. These are recommended if you only want to have a single expression. With multiple expressions, use the function forms that use `{}` blocks. Notice also, that there are two forms that don't have arguments! This is just a shorthand.
Arguments generally look like this:

    def foo (x, y, z, b, a, c) = a * c + b / y + z * x * x

And if you had read the [Getting Started with Basic Syntax tutorial](https://github.com/christopherdumas/Bike/wiki/Getting-Started-with-Basic-Syntax), like you should have, you will know how to call a function:

    foo(1, 2, 3, 4, 5, 6)

That's it! It's that simple!
But not quite....
## Lambdas
What is **that**! Let's ask wikipedia:

> In computer programming, an anonymous function (also function literal or lambda abstraction) is a function definition that is not bound to an identifier. Anonymous functions are often:
>
> 1. arguments being passed to higher-order functions, or
> 2. used for constructing the result of a higher-order function that needs to return a function.
>

Wow! That looks super computer science-y. It doesn't sound useful either! Why would you want these in a modern, non-experimental programming language!? Well, let's look at JavaScript real quick. In JS, when we want to listen for a mouse click, guess what we do:

    myElement.addEventListener('click', function (e) { <...do stuff...> });

OK, that looks pretty normal! But wait a sec, before you move on: look again at that `function`. It has no name! **Gasp!** Its a lambda! And the function that uses it, `addEventListener`, that must be the fabled **higher-order function**! Yep. In Bike, it doesn't quite look like that, though:

    { (e) -> <...do stuff...> }

A little heavy on symbols, but definitely less verbose! Now, let's see some uses:

    Wheels.List.map({ (e) -> e * 2 }, [1, 2, 3]) #=> [2, 4, 6]

Now, that's pretty cool! What about if we don't want to save the result, but just iterate, like a `for` loop? Then this is just for you:

    Wheels.List.each({ (e) -> println(e) }, [1, 2, 3])

You might now be wondering, why are the lambdas in front? Well, that brings me to an important point:

## Currying
MMMM, yummy. No, wait! It's a programming thing! Let's go to wikipedia again:

>In mathematics and computer science, currying is the technique of translating the evaluation of a function that takes multiple arguments into evaluating a sequence of functions, each with a single argument. It was introduced by Moses Schonfinkel and later developed by Haskell Curry.

Ok, well that doesn't explain much. Let's take a look at it in detail:

    def add (x, y) = x + y
    let add1 = add(1) # define a variable by currying this function
    add1(1) #=> 2

Wow! This looks cool. How does it work? When you curry, you give a function only part of the arguments it needs, so it returns a function that takes the rest of the arguments. this way, you can easaly do really cool stuff like:

    let print_all = Wheels.List.each({ (e) -> println(e) })
    print_all([1, 2, 3])

Cool, huh? See, it makes it really easy to do all kinds of cool things with functions and lambdas. And that's why the lambdas come first!

## Alternative Ways to Call a Function
There are is one other way to call a function. This method only works for single argument functions, but it is very useful:

    1 |> add1 |> add1 |> add1 #=> 4

Currently, this operator is slightly buggy and not quite up to standard, but it soon will be!