Tinkerbell bundles `tink.devtools.Debug`, which aims at facilitating debugging. Currently, there is one straight forward macros for logging and assertions respectively, and they are called ... wait for it ... `log` and `assert`. Please note that both macros are skipped when not compiling in debug mode.

## Debug.log

What the macro does is take a variable number of expressions and generate a vanilla `trace`-statement, that prints out the expressions and their values. Also, the generated expression evaluates to the value of the first expression. What this means is you can wrap any expression in a log statement without side effects. And as long as any further parameters you add are side-effect free, the whole statement stays side-effect free.  
This should make it simpler to insert log statements into terse code.

**Example:**

	var a = [1, 2, 3, 4];
	var b = { foo: 5 };
	var c = "hello";
	if (a[1] < b.foo) say(c);

	//now let's assume, the above doesn't do what's expected and so we want to log a few things:
	if (tink.devtools.Debug.log(a[1] < b.foo, a[1], b.foo, c)) trace(c);

	//the line above is translated to:
	if ({
		var tmp;//actually "tmp" is not the identifier used here. Tink will instead generate a variable name that is more likely to be unique.
		trace(["a[1] < b.foo : " + (tmp = a[1] < b.foo), "a[1] : " + a[1], "b.foo : " + b.foo, "c : " + c].join(", "));
		tmp;
	}) say(c);
	//so this will output: a[1] < b.foo : true, a[1] : 2, b.foo : 5, c : hello

As said before, `log` will generate plain `trace` statements so that it integrates well with any logging utilities that build upon `haxe.Log.trace`, such as [haxe.Firebug](http://haxe.org/api/haxe/firebug).  
When not in debug mode, the `log` macro will merely return the first expression.

## Debug.assert

This variadic macro allows you to just write a number of expressions of type bool, all of which will be checked against `true` at runtime. If a check fails, then the macro will throw an exception, telling you which expression did not evaluate to `true`. 
It is planned for the thrown exception to also contain information about the values of the sub-expressions. 