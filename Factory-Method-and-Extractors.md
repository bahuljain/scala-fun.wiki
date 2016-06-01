- `def unapply(object: S): Option[(T1, ..., Tn)]` extractor for multiple values.

  ```scala
  class User(val name: String, val age: Int)

  object User {
  	// factory method
	def apply(name: String, age: Int): User = new User(name, age)

	// extractor method
	def unapply(user: User): Option[(String, Int)] = Some(user.name, user.age)
  }

  object UserTest extends App {
	// factory method called here.
	val person: User = User("bahul", 23)

	// unapply method called here.
	val User(name, age) = person
	val n User a = person
  }
```

- with case classes extractors come for free.

- `def unapply(object: S): Boolean` is a boolean extractor. When used in a
pattern, the pattern will match if the extractor returns true. Otherwise the
next case, if available, is tried.

- `x :: xs` or `x #:: xs` or `name User age` Scala also allows extractors to be
used in an infix notation, although it seems more appropriate for lists and
streams

- `def unapplySeq(object: S): Option[Seq[T]]` is an extractor takes an object of
a certain type and de-structures it into a sequence of extracted values, where
the length of that sequence is unknown at compile time.

	```scala
	object Names {
		def unapplySeq(input: String): Option[Seq[String]] = {
			val names = input.split(" ")
			if (names.forall(_.isEmpty())) None
			else Some(names)
		}
	}

	object SequenceExtractor extends App {
		val names: String = "Bahul Zappos Stripe Nivea"

		names match {
			case Names(first, _*) => println(first)
			case _ => println("Nothing")
		}
	}
	```

- `def unapplySeq(object: S): Option[(T1, .., Tn-1, Seq[T])` is an extractor that
combines fixed and variable parameter extraction