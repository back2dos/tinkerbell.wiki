The `tink_core` package is [separately available on haxelib](http://lib.haxe.org/p/tink_core) and contains a set of lightweight tools for robust programming. Currently, these are two types found in the `tink.core.types` package:

	enum Option<T> {
		Some(value:T);
		None;
	}
	enum Outcome<Data, Failure> {
		Success(data:Data);
		Failure(?failure:Failure);
	}

The `Option` is a [common type in functional programming](http://en.wikipedia.org/wiki/Option_type). Because haXe currently will not treat `Null<T>` differently from `T`, `Option` offers a safer way to represent an optional value. The language semantics will force client code to check whether you have `Some(value)` or `None`.

The `Outcome` is not entirely unlike `Option`, and represents the generic result of an operation that can fail. This is a way of doing error reporting without resorting to exceptions or [sentinel values](http://en.wikipedia.org/wiki/Sentinel_value). Because switching on `Outcome` all the time can become tedious, the module where `Outcome` resides also defines `OutcomeTools`, a set of helper functions best leveraged by simply [`using tink.core.types.Outcome`](http://haxe.org/manual/using).

This will give you a number of helper methods:

* `function sure<D,F> ( outcome:Outcome<D,F> ):D`  
Will return the result in case of success or throw an exception otherwise. Therefore the exception is raised not when an operation fails, but when other code doesn't handle failure at all.

* `function toOption<D,F> ( outcome:Outcome<D,F> ):Option<D>`  
Will transform an `Outcome` into an `Option`. Information on failure is thereby lost.
* `function toOutcome<D> ( option:Option<D>, ?pos:haxe.PosInfos ):Outcome<D, String>`  
Converts an `Option` into an `Outcome`, where `Some(value)` is considered success and `None` is considered failure, with an error message.
* `function orUse<D,F> ( outcome:Outcome<D,F>, fallback:D ):D`  
Attempts to get data from a successful `Outcome` or returns a `fallback` otherwise.
* `function orTry<D,F> ( outcome:Outcome<D,F>, fallback:Outcome<D,F> ):Outcome<D,F>`  
If the `outcome` failed, uses `fallback` instead. Note that this can still be a failure.
* `function equals<D,F> ( outcome:Outcome<D,F>, to:D ):Bool`  
Tells whether an `Outcome` is successful and the value is equal to `to`.
* `function map<A,B,F> ( outcome:Outcome<A,F>, transform:A->B ):Outcome<B, F>`  
Returns a new `Outcome`, where the success (if any) is transformed with the given transformer.
* `function asSuccess<D,F> ( data:D ):Outcome<D,F>`  
Converts an arbitrary value to a successful `Outcome`.
* `function asFailure<D,F> ( reason:F ):Outcome<D,F>`  
Converts an arbitrary value to a failed `Outcome`.
* `function isSuccess<D,F> ( outcome:Outcome<D,F> ):Bool`  
Tells whether an outcome was successful.