Tinkerbell bundles `tink.Debug`, which aims at making logging a lot easier. Currently, there's only one straight forward macro for logging, at it's called ... wait for it ... `log`.

What the macro does is take a variable number of expressions and generate a vanilla `trace`-statement, that prints out the expressions and their values. Also, the generated expression evaluates to the value of the first expression. What this means is you can wrap any expression in a log statement without side effects. And as long as any further parameters you add are side-effect free, the whole statement stays side-effect free.  
This should make it simpler to insert log statements into terse code.

**Example:**

	var a = [1, 2, 3, 4];
	var b = { foo: 5 };
	var c = "hello";
	if (a[1] < b.foo) say(c);

	//now let's assume, the above doesn't do what's expected and so we want to log a few things:
	if (tink.Debug.log(a[1] < b.foo, a[1], b.foo, c)) trace(c);

	//the line above is translated to:
	if ({
		var tmp;//actually "tmp" is not the identifier used here. Tink will instead generate a variable name that is more likely to be unique.
		trace(["a[1] < b.foo : " + (tmp = a[1] < b.foo), "a[1] : " + a[1], "b.foo : " + b.foo, "c : " + c].join(", "));
		tmp;
	}) say(c);
	//so this will output: a[1] < b.foo : true, a[1] : 2, b.foo : 5, c : hello

As said before, `log` will generate plain `trace` statements so that it integrates well with any logging utilities that build upon `haxe.Log.trace`, such as [haxe.Firebug](http://haxe.org/api/haxe/firebug).