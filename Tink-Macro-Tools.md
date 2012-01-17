Tinkerbell offers a variety of macro tools to help writing your own macros.  
[They are available separately on haxelib as `tink_macros`.](http://lib.haxe.org/p/tink_macros)

Although there is a somewhat bigger inner structure to the `tink.macro.tools`-package hosting them, there are only two modules you actually want to use:

## <a name="macrotools">MacroTools</a>

This module combines a number of classes, that are intended for use through `using`-syntax. This includes:

1. Short notation for expressions as `EThrow(someExpr).at(somePosition)`, that is a little more intuitive and concise than `{ expr: someExpr, pos:somePosition }`. Also the position can be omitted and defaults to `Context.currentPos()`, which turns out to be what you want most of the time.
2. Shortcuts for common expressions. Examples:

		"pack.subpack.Module.Cls.method".resolve().call([e1, e2, e3]) 
		//becomes:
		pack.subpack.Module.Cls.method(<e1>, <e2>, <e3>)

		condition.cond(consequence, alternative)
		//becomes:
		if (<condition>) <consequence> else <alternative>

		[st1, st2, st3].toBlock() 
		//becomes:
		{ <st1>; <st2>; <st3>; }

		//...

3. Conversion for `ComplexType` <-> `Type` - both ways through outrageous but reliable (as far as I can tell) hacks :-D
4. String conversion for expressions and types (`Expr` and `ComplexType` are extended by a `toString`-method)
5. ...

Please note that `MacroTools` is mostly there for reasons of flexibility. The package may be refactored in the future, but the behavior of `MacroTools` itself will remain. Or to be more precise: I will endeavor to document any changes to it henceforth.

## <a name="ast">AST</a>

This is one of Tinkerbell's more "magic" feature. The class `AST` declares a single macro that is used for macro creation through substitution in expression trees.

Consider this macro:

	@:macro static public function setter(e:Expr, field:String) {
		return AST.build( {
			var tmp = $e;
			function (v) {
				return $e.eval__field = v;
			}
		});
	}

Expansion of the inner macro probably wouldn't clarify a thing. Simply put, it takes any expression and returns its AST, all the while performing a number of substitutions:

- `$ident` will be replaced with the value of `ident` in the outer context
- `$(anything)` will be replaced with the value of `anything` in the outer context. Thus `$ident` is actually equivalent to `$(ident)`.
- strings starting with `eval__` will be substituted by the value the identifier defined by the rest of the string will evaluate to in the outer context (so in the upper example, "where `eval__field` was there will be the value of `field`")
- strings starting with `tmp` will be substituted by a unique identifier as best as possible. The same string will be substituted by the same identifier again and again. This is so that one can simply use temporary variables in macros with low risk of colliding with outer context.

The above macro in action:

	var o = { foo: 5 };
	var s = setter(o, 'foo');
	trace(o);//{ foo => 5 }
	s(10);
	trace(o);//{ foo => 10 }
	//var s = setter(o, 'bar');//if uncommented, will fail with "{ foo : Int } has no field bar"

### Notes

- `AST.build` requires you to import `haxe.macro.Expr` to the calling scope. This limitation could be lifted, but the expected performance cost seems too high. Feel free to provide a patch and some numbers to prove me wrong ;)
- `AST.build` is very stable. It is one of the oldest and most reviewed parts of the library (had over a dozen rewrites thus far). 
- `AST.build` accepts a `Position` parameter. I suggest using it, otherwise tracking down errors can become a nightmare quickly.
- The return type of `AST.build` is unknown to haXe because of limitations of calling macros in macros. If your outer macro is not in an `#if macro`-block, the compiler will pickup the type in the non-macro pass and even offer you auto-completion for `Expr` and you can easily forget. So please beware of that.
- `AST.build` should be used with caution, partly because of the limitation above. Walking around in macro-in-macro-land with limited type safety is not really robust. Most common tasks can be solved with `MacroTools` instead. `AST.build` is perfectly suitable for prototyping and playing around, figuring out the right syntax and so forth. Almost all my macros start out based on it, and all important ones get broken down to `MacroTools` instead, which gives you power and safety at a reasonable overhead.