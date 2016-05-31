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

