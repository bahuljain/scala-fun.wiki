- ad-hoc (method overloading) and retroactive polymorphism

- creating a type class
	```scala
	trait NumberLike[T] {
		def plus(x: T, y: T): T
		def divide(x: T, y: Int): T
		def minus(x: T, y: T): T
	}
	```
- members of type classes are usually singleton objects. They can be created by
extending the type class.

- type class members become implicitly available by using the `implicit` keyword
before each of the type class implementation.

	```scala
	object NumberLike {
		implicit object NumberLikeDouble extends NumberLike[Double] { ... }
		implicit object NumberLikeInt extends NumberLike[Int] { ... }
	}
	```

- coding up against type classes:
	```scala
	def mean[T](xs: Vector[T])(implicit ev: NumberLike[Double]): T = { ... }
	```

- the `implicit` second parameter in the above definition constrains the parameter types
to a specific type class.

- `@implicitNotFound` can be used to customize the error message obtain when no
implicit value is found.

- a nested type is bound to a specific instance of the outer type, not the outer
type itself... see _path-dependent types_...