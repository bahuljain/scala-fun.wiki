- `f compose g` returns a function that first applies `g` on the argument and then
applies function `f` to the result of that.

- `f andThen g` returns a function that first applies `f` on the argument and then
applies function `g` to the result of that.

- to chain multiple functions that just transform data without changing type we
can use `Function.chain()` and pass the sequence of functions to it. **coolest shit ever**

	```scala
	val pipeline = Function.chain(Seq(
  	addMissingSubject,
  	checkSpelling,
  	removeInappropriateLanguage,
  	addAdvertismentToFooter
	))
	```