- the class of data structures on which functions such as `map` and `flatMap`
can be applied to are called **monads**.

- monad M is a parametric type `M[T]` with `flatMap` and `unit` operations.

	```scala
	trait M[T] {
		def flatMap[U](f: T => M[U]): M[U]
	}

	def unit[T](x: T): M[T]
	```

- `unit` functions for some common monads:

	1. **List**:  unit(x) ==> List(x)
	1. **Set**:  unit(x) ==> Set(x)
	1. **Option**:  unit(x) ==> Some(x)
	1. **Generator**:  unit(x) ==> single(x)

### Monad Laws

1. Associativity: `m flatMap f flatMap g == m flatMap (x => f(x) flatMap g)`
2. Left Unit: `unit(x) flatMap f == f(x)`
3. Right Unit: `m flatMap unit == m`

- `Try` is not monad since left unit law fails. `Try(expr) flatMap f != f(expr)`
since left-hand side never raises a fatal exception but the right hand side can.