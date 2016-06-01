> Implicit definitions are those that the compiler is allowed to insert into a
> program in order to fix any of its type errors. 

These can make existing libraries much more pleasant to deal with by letting you leave out tedious, obvious details that obscure the interesting parts of your code. Used tastefully, this results in code that is focused on the interesting, non-trivial parts of your program.

### Rules 

**1. Marking Rule**: Only definitions marked using `implicit` keyword are available to compiler.  

**2. Scope Rule**: 
  - An inserted implicit conversion must be in scope as a single identifier, or be associated with the source or target type of the conversion.
  - The compiler will also look for implicit definitions in the companion object of the source or expected target types of the conversion.

**3. Non-Ambiguity Rule**: An implicit conversion is only inserted if there is no other possible conversion to insert, i.e. it will refuse to choose between two possible implicit conversions.

**4. One-at-a-time Rule**: The compiler does not insert further implicit conversions when it is already in the middle of trying another implicit. The compiler will never rewrite `x + y` to `convert1(convert2(x)) + y`.

**5. Explicits-First Rule**: The compiler will not change code that already works.

### Use Cases

**1. Implicits conversion to an expected type**: Whenever the compiler sees an X, but needs a Y, it will look for an implicit function that converts X to Y.
  
  ```scala
  val j: Int = 3.5    // does not compile

  implicit def doubleToInt(x: Double): Int = x.toInt
  val i: Int = 3.5    // compiles correctly with i = 3
  ```

**2. Converting the Receiver**: Implicit conversion is applied to the receiver of a method call, i.e. the object on which the method is invoked. This has two main uses:

  1. Interoperating with new types

  ```scala
  class Rational(n: Int, d: Int) {
    def + (that: Rational): Rational = ...
  }
 
  implicit def int2rational(x: Int) = Rational(x,1)
  1 + Rational(1,2)    // converts 1 to rational then uses the + method of class Rational
  ``` 
  
  similarly with classes (pimp my library)
 
  ```scala
  implicit class RichString(val s: String) {
    def incr = s.map(c => (c + 1).toChar)
  }

  "HAL".incr    // returns the string "IBM"
  ```
  
  2. Simulating new syntax: e.g. `Map(1 -> "one", 2 -> "two", 3 -> "three")`. It seems like new syntax has been added.

**3. Implicit Parameters**: Compiler inserts `implicits` within the entire last curried argument list. For e.g. the compiler might replace `someCall(a)` with `someCall(a)(b, c, d)`. For this, not only must the inserted identifiers, such as `b`, `c`, and `d` be marked implicit where they are defined, but also the last parameter list in `someCall`’s definition must be marked implicit.

  ```scala
  def greet(name: String)(implicit prompt: PreferredPrompt,
    drink: PreferredDrink) { .... }

  // here the parameters 'prompt' and 'drink' should be available as implicit in the current scope
  greet("Joe")    
  greet("Joe")(prompt, drink)    // this also works perfectly.
  ```

**Style Rule**: Use custom role-determining named type for types of implicit parameters.

### View Bounds

Sometimes when implicit arguments are never explicitly used anywhere, they can be removed from the parameter list using View Bounds.

```scala
def max[T](elements: List[T])(implicit ord: T => Ordered[T]): T = { ... }

def max[T <% Ordered[T]](elements: List[T]): T = { ... }    // same as above function
```

`T <% Ordered[T]` means `T` can be treated as (or can be converted to) `Ordered[T]` whereas `T <: Ordered[T]` means `T` is a subtype of `Ordered[T]`.

### Debugging

```scala
$ scalac -Xprint:typer filename.scala
``` 

shows how the code looks like after all implicit conversions have been added by the type checker.