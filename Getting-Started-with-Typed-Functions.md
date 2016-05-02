Since Bike doesn't really use static types, typed functions will work a little differently from what you probably expected. Basically, every value in Bike is tagged with a type name, and when you specify a type for an argument or return value, it just checks the tag at runtime. Here is an example of a typed function:

```
def typed_function(a: Number, b: Number, c: String): String = c * (a + b)
```

Type tags are also equal to class names or algebraic datatype names, or package names (and yes, packages are values! :)


### List of types
* String
* Number
* Object
* Function
* Symbol
* Array
* Class
* Bool
* Any class, package, or algebraic datatype name