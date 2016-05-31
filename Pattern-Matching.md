> A pattern match includes a sequence of alternatives, each starting with the keyword `case`. Each alternative includes a pattern and one or more expressions, which will be evaluated if the pattern matches.

- **Typed Patterns**: types in patterns allowed (wow).

	```scala
	case x : List[Any] =>
	case y : Any =>
	```

- **Patterns in value definitions**.

	```scala
	val person: User = User("bahul", 23)
	val User(name, age) = person
	```

- **Patterns in for-comprehensions**.

	```scala
	val lists = List(1, 2, 3) :: List.empty :: List(5, 3) :: Nil

	for {
		list @ head :: _ <- lists
	} yield list.size
	```

- variables enclosed in back ticks allows them to be used as constant patterns in
pattern matching.

	```scala
	val pi = Math.pi
	Math.E match {
		case `pi` => "..."
		case _ => "...."
	}
	```

- `_*` - this pattern matches any number of elements in a sequence, including zero elements

	```scala
	list match {
		case List(0, _*) => println("found list starting with 0")
		case _ => println("whatever")
	}
	```

- `case x :: xs @ List(1,2,3) => println(xs)` - this binds the pattern
`List(1,2,3)` to the variable xs which can then be used on the right hand side.
This is similar to OCaml construct `as` in pattern matching.

- `sealed` - sealed class cannot have any subclasses apart from the ones created
in the same file. Important for pattern matching as it restricts the cases
possible, and helps the compiler give concrete warnings while making erroneous
pattern matches.

- `(x: @unchecked) match { ... }` - annotation in the selector expression of pattern matching
suppresses exhaustive pattern checking for the patterns that follow.

- `(x: @switch) match { ... }` - annotation provides a warning if the match
expression cannot be compiled down to a `tableswitch` or a `lookupswitch` for
faster performance.