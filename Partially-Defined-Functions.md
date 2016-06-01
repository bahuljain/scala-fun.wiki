- defined only on specific inputs; really concise and helpful at times. Use the
`isDefinedAt` method to check if a partial function is defined for a particular
input.

- combination of map and filter on lists.

	```scala
	val wordFrequencies = ("habitual", 6) :: ("and", 56) :: ("consuetudinary", 2) ::
		("additionally", 27) :: ("homely", 5) :: ("society", 13) :: Nil

	println(wordFrequencies.collect {
		case (w, f) if f > 3 => w
	})
	```

- provide means to be chained, allowing for a neat functional alternative to the [chain of responsibility pattern](https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern) from OOP.

- `fooHandler orElse barHandler orElse bazHandler` is a chain of partial
functions that passes on control to the next function if the current one is not
defined on a particular input.

- `pf.lift` converts a partial function to a normal function that returns
`Some[A]` for inputs that are defined by the partial function and a `None`
otherwise.

- `Function.unlift(f)` converts a function that returns an `Option` to a partial function.