- clean way to handle exceptions. Enclose block of code that might throw an
exception in a Try construct. Return type is of instance `Try[A]` that can
either have a value `Success(A)` or `Failure(exception)`.

	```scala
	def get(arr: Array[Int], pos: Int): Try[Int] = Try(arr(pos))

	val arr = Array(1, 2, 3, 4, 5, 6, 7)
	val success = get(arr, 5) // Success(6)
	val fail = get(arr, -1) // Failure(java.lang.ArrayIndexOutOfBoundsException: -1)
	```

- Again, like Option Type, this type can also be viewed as a Collection, so all
map, flatMap, filter, foreach, etc functions can be applied.

- `filter` returns a `Failure` if predicate does not hold true or the original
value is a Failure else it returns Success.

- using in for comprehensions

	```scala
	def parseURL(url: String): Try[URL] = Try(new URL(url))

	def getURLContent(url: String): Try[Iterator[String]] =
		for {
			url <- parseURL(url)
			connection <- Try(url.openConnection())
			is <- Try(connection.getInputStream)
			source = Source.fromInputStream(is)
		} yield source.getLines()
	```

#### Recover

- takes a partial function and returns another Try.
	- Success -> Success
	- Failures which partial function handles -> Success
	- not handled failures -> Failure.

	```scala
	val value = get(arr, -1) recover {
		case e: java.lang.ArrayIndexOutOfBoundsException => Int.MinValue
	}
	```