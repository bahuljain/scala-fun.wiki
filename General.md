- `mkString(sep)` is a similar to join in python. Loved that feature in python.

- `" " * 3` replicates the string 3 times. Very very awesome and useful.

- the awesome multiline feature, with formatting options. Also no need to escape
single and double quotes.

	```scala
	val s = """This is known as a
	|"multiline" string
	| or 'heredoc' syntax.""" stripMargin
	```

- `s"1 + 1 = ${1 + 1}"` is the cool string interpolation technique. Use `f"..."`
for type safe interpolation.

- `def echo(args: String*)` denotes repeated parameters similar to kwargs in
python. It passes a variable length argument list. Equivalent to Array[String]

- to pass an array as a repeated parameter append by `: _*` like `echo(arr: _*)`

- `@tailrec` annotation gives warning at compile time if the function is not
tail recursive.

- `fn.curried` converts a multiple parameter function to a curried function. The
reverse of that is `Function.uncurried(fn)`.

- `add(_: Int, 10): Int` is a **partially applied function**, that returns a function
that takes an Int and returns an Int. Somewhat similar to currying..

- `flatmap` is a complete genius.

- different ways to create a list:

	```scala
	val x = 1 :: 2 :: 3 :: Nil
	val x = List(1,2,3)
	val x = List.range(1, 10) 	//end exclusive
	val x = List.range(0, 10, 2)
	val x = List.fill(3)("foo")
	val x = List.tabulate(5)(n => n * n)
	```

- `zipWithIndex` should be very useful.

- `Pure OO`  Everything is an object :)

- to create a copy of an object with some changes in initialization of constructor
parameters use `obj.copy(arg = something)`

- `require(denom != 0)` is really cool construct that puts a condition on the
arguments of a class or method definition.

- Scala supports Rank-1 polymorphism. That means generic functions cannot take
generic functions as arguments.

- for-comprehension translates to a composition of `flatMap`, `withFilter` and
`map`