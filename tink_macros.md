The `tink_macros` package is [separately available on haxelib](http://lib.haxe.org/p/tink_macros) and aims at greatly facilitating macro development.

It has three main components:

- [Macro tooling with `tink.macro.tools.MacroTools`](#wiki-tooling): provides a set of [extensions](http://haxe.org/manual/using) to most of the [common macro types](http://haxe.org/api/haxe/macro/):
- [Type building with `tink.macro.build.MemberTransformer`](#wiki-building): provides a simplified infrastructure to perform [type building](http://haxe.org/manual/macros/build)
- [AST building with `tink.macro.tools.AST`](#wiki-ast): provides a form of [quasi-quotation](http://en.wikipedia.org/wiki/Quasi-quotation), which is a rather complicated term describing the natural way one would expect things to work

## <a name="tooling">Macro Tooling</a>

The module `tink.macro.tools.MacroTools` bundles a whole number of extensions to facilitate operating on the types used by macros. Be sure to get familiar with `Outcome` from `tink_core` as quite a number of operations return it.

Overview:

- [Expression tools](#wiki-expression_tools)
  - [Basic functions](#wiki-expression_tools_basic)
  - [Extracting constants](#wiki-expression_tools_constants)
  - [Building simple expressions](#wiki-expression_tools_simple)
  - [Building complex expressions](#wiki-expression_tools_complex)
  - [Type inspection](#wiki-expression_tools_inspection)
  - [Advanced stuff](#wiki-expression_tools_advanced)
- [Type tools](#wiki-type_tools)
- [Function tools](#wiki-functions_tools)
- [Operation tools](#wiki-operation_tools)
- [Position tools](#wiki-position_tools)

Here is some example code to illustrate how `MacroTools` can be used to write more concise code:

	package ;

	import haxe.macro.Expr;
	import haxe.macro.Context;
	
	using tink.macro.tools.MacroTools;

	class Main {
		static function main() {
			times_std(trace('Hello, echo!'), 10);
			times_tink(trace('Hello, echo!'), 10);
		}	
		//the standard way
		@:macro static function times_std(body:Expr, count:ExprRequire<Int>):Expr {
			var here:Position = Context.currentPos();
			function make(e:ExprDef):Expr
				return { expr: e, pos: here };
			
			var zero:Expr = Context.makeExpr(0);
			
			var loopVar:Expr = make(EConst(CIdent('i'))),
				loopTarget:Expr = make(EBinop(OpInterval, zero, count));
			
			var loopHead:Expr = make(EIn(loopVar, loopTarget));
			
			return make(EFor(loopHead, body));
		}	
		//the tink way
		@:macro static function times_tink(body:Expr, count:ExprRequire<Int>):Expr {
			return OpInterval.make(0.toExpr(), count).iterate(body);
			//Reads: make an interval between the constant expression 0 and count and iterate over it using body
		}	
	}

Here's an overview of all the helpers MacroTools will give you. Because of `using` the first argument becomes the "owner" of the function.

###<a name="expression_tools" /> Expression tools

####<a name="expression_tools_basic" /> Basic functions

- `function at(e:ExprDef, ?pos:Position):Expr`  
A short hand for creating expression as for example `EReturn(value).at(position)`, instead of the more verbose `{ expr: EReturn(value), pos: position }`.
If `pos` is omitted, it defaults to `Context.currentPos()`
- `function ifNull(e:Expr, fallback:Expr):Expr`  
Because optional arguments to macros actually are not `null`, but in fact `EConst(CIdent('null'))`, you can use this to easily substitute those against a default value.
- `function reject(e:Expr, ?reason:String):Dynamic`  
Rejects an expression and displays a generic or custom error message
- `function toString(e:Expr):String`  
Converts an expression into the corresponding haXe source code
- `function log(e:Expr, ?pos:Position:PosInfos):Expr`  
Traces the string representation of a haXe expression and returns it right away. Very convenient way to see why the hell your macro isn't working.

####<a name="expression_tools_constants" /> Extracting constants

- `function isWildcard(e:Expr):Bool`  
Checks whether an expression is the identifier `_`
- `function getInt(e:Expr):Outcome<Int, MacroError<String>>`  
Attempts extracting an integer constant from an expression
- `function getString(e:Expr):Outcome<String, MacroError<String>>`  
Attempts extracting a string constant from an expression
- `function getIdent(e:Expr):Outcome<String, MacroError<String>>`  
Attempts extracting an identifier from an expression. Note that an identifier can be a CIdent or CType, with the only difference being the capitalization of the first letter.
- `function getName(e:Expr):Outcome<String, MacroError<String>>`  
Attempts extracting a name, i.e. a string constant or identifier from an expression

####<a name="expression_tools_simple" /> Building simple expressions

- `function toExpr(v:Dynamic, ?pos:Position):Expr`  
Converts a constant to a corresponding haXe expression. For example `5` would become `{ expr: EConst(CInt('5'), pos: pos }`
- `function field(e:Expr, field:String, ?pos:Position):Expr`  
Creates a field access to a given expression.
- `function call(e:Expr, ?params:Array<Expr>, ?pos:Position):Expr`  
Creates a call to a given expression.
- `function unOp(e:Expr, op:UnOp, ?postFix:Bool = false, ?pos:Position):Expr`  
Creates a unary operation on a given expression.
- `function binOp(e1:Expr, e2:Expr, op:BinOp, ?pos:Position):Expr`  
Creates a binary operation on a given expression.
- `function drill(parts:Array<String>, ?pos:Position):Expr`  
Creates an expression, that "drills" through an array of Strings as a chain of identifiers. For example `['foo', 'bar', 'baz'].drill()` will generate the code `foo.bar.baz`.
- `function resolve(s:String, ?pos:Position):Expr`  
A shortcut to drill, only with a '.'-separated path. Especially helpful when calling global functions: `"haxe.Log.trace".resolve().call(["Hello world".toExpr()])`
- `function add(e1:Expr, e2:Expr, ?pos:Position):Expr`  
A shorthand to return the sum of two expressions
- `function assign(target:Expr, value:Expr, ?pos:Position):Expr`
Generates an assign statement.

####<a name="expression_tools_complex" /> Building complex expressions

- `function toBlock(exprs:Iterable<Expr>, ?pos:Position):Expr`  
Takes multiple expressions and turns them into a block
- `function toMBlock(exprs:Array<Block>, ?pos:Position):Expr`  
Takes multiple expressions and turns them into a *mutable* block, i.e. if you modify the `exprs` given to this function, the expression will be affected. Use this with care! Especially, do not return expressions to client code that you intend to modify further. This can lead to weird behavior and errors that are hard to track, even more so because all this happens at macro time.
- `function toArray(exprs:Iterable<Expr>, ?pos:Position):Expr`  
Takes multiple expressions and turns them into an array declaration.
- `function toFields(object:Dynamic<Expr>, ?pos:Position):Expr`  
Takes a key-value-map and turns it into an object declaration.
- `function define(name:String, ?init:Expr, ?typ:ComplexType, ?pos:Position):Expr`  
Generates a variable declaration. Please note that the parent expression of a variable declaration must be a block.
- `function cond(cond:ExprRequire<Bool>, cons:Expr, ?alt:Expr, ?pos:Position):Expr`  
Generates a simple if statement.
- `function iterate(target:Expr, body:Expr, ?loopVar:String = 'i', ?pos:Position):Expr`  
Will loop over `target` with a loop variable called `loopVar` using `body`-

####<a name="expression_tools_inspection" /> Type inspection

- `function is(e:Expr, c:ComplexType):Bool`  
Tells you whether a given expression has a given type. 
If you have a `Type` at hand, use `toComplex` to convert it to a complex type.
- `function getIterType(target:Expr):Outcome<Type, MacroError<Dynamic>>`  
Inspects, whether an expression is iterable (i.e. `Iterable` or `Iterator`) and returns the element type if so.
- `function typeof(expr:Expr, ?locals):Outcome<Type, MacroError<Dynamic>>`  
Attempts to determine the type of an expression.

####<a name="expression_tools_advanced" /> Advanced stuff

- `function transform(source:Expr, transformer:Expr->Expr, ?pos:Position):Expr`  
Will traverse an expression inside out and build a new one through the supplied transformer.
- `function substitute(source:Expr, vars:Dynamic<Expr>, ?pos:Position):Expr`  
Will build a new expression substituting identifiers given found as fields of `vars` through the corresponding expressions.
- `function map(source:Expr, f:Expr->Array<VarDecl>->Expr, ctx:Array<VarDecl>, ?pos:Position):Expr`  
Similar to transform, but handles expressions in top-down order and keeps track of variable declarations. Only expressions that are not changed by the transformer function f are traversed further.
- `function tag<D>(e:Expr, data:D):Expr`  
Will annotate an expression. This is basically done by creating a block such as `{ id; e; }`, where `id` is an integer constant used to link the expression to its annotation. This works because in haXe blocks evaluate to their last expressions. As a consequence of that, you can tag an expression multiple times, shadowing the previous annotations.
- `function untag<D>(e:Expr):{ data:D, e:Expr }`  
Will extract the annotations from an expression. Will throw an exception if no annotation is found. This will probably change in the future.
- `function partial<D>(c:ComplexType, data:D, ?pos:Position):Expr`  
Similar to `tag` will return an expression, only this time it is simply `null` with a given type. This only makes sense if `c` defines any functions callable when it's null (i.e. macro members or extension methods).
- `function bounce(f:Void->Expr, ?pos:Position):Expr`  
This is a way to "bounce" out of a macro for a while. Assume you have this expression: `{ var a = 5, b = 6; a + b; }` and you want to analyze the second statement, you either have to track variables manually, or you won't be able to determine the expression's type. What you would do here is something like this (stupid example):  

         function onBounce() { trace(block[1].typeof().sure()); return block[1]; }
         [block[0], onBounce.bounce(block[1].pos)].toBlock();
- `function match(e:Expr, pattern:Expr):Outcome<{ exprs:Dynamic<Expr>, names:Dynamic<String> }, String>`  
This will match the target expression against a pattern. The pattern can extract variable sub-expressions and names, prefixed with EXPR__ and NAME__ respectively, e.g.:

         var e = macro for (i in 0...10) trace(i);
         var pattern = macro for (NAME__loopVar in EXPR__loopTarget) EXPR__loopBody;
         switch(e.match(pattern)) {
             case Success(res):
                  trace([
                      res.names.loopVar, 
                      res.exprs.loopTarget.toString(), 
                      res.exprs.loopBody.toString()
                  ]);
                  //output: [i, (0...10), trace(i)]
             default:
         }

###<a name="type_tools" /> Type tools

- `function getID(t:Type, ?reduced = true):Null<String>`  
Returns a String identifier for a type if available. By default, the type will be reduced prior to getting its name (typedefs are resolved etc.). With `reduced = false` you can also get the name of a typedef.
- `function getFields(t:Type, ?substituteParams = true):Outcome<Array<ClassField>, String>`  
Attempts to get all fields of a type. By default, this call will perform a parameter substitution, i.e. called on `Array<Int>`, `pop` will be of type `Void->Int`. With `substituteParams = false`, `pop` will be of type `Void->T` instead. 
- `function toString(t:ComplexType):String`  
Converts a `ComplextType` to corresponding haXe code. You will find that `Type` actually is automatically converted to rather readable strings.
- `function isSubTypeOf(t:Type, of:Type, ?pos:Position):Outcome < Type, MacroError<Dynamic> >`  
Checks whether one type is a subtype of another. Returns an `Outcome` to give back information on *why* `t` is not a subtype of `of`.
- `function toType(t:ComplexType, ?pos:Position):Outcome<Type, MacroError<Dynamic>>`  
Attempts converting a `ComplextType` to a `Type`. This can fail for a number of reasons, such as no actual type being known for a supplied path.
- `function asTypePath(s:String, ?params:Array<TypeParam>):TypePath`  
Will build a `TypePath` from a '.'-separated path.
- `function asComplexType(s:String, ?params:Array<TypeParam>):ComplexType`  
A shortcut to `asTypePath` to build a `ComplexType` from a '.'-separated path.
- `function reduce(type:Type, ?once:Bool):Type`  
Reduces a type by following `TType` and resolving `TLazy`.
- `function isVar(field:ClassField):Bool`  
Will tell you whether a field is a variable or not. Signature is likely to change soon.
- `function toComplex(type:Type, ?pretty = false):ComplexType`  
Will convert a `Type` to a `ComplexType` through a bit of a hack. The intermediary resulting code is rather unreadable. You can avoid this by setting `pretty` to true, but this option is not yet fully supported.

###<a name="functions_tools" /> Function tools

- `function toExpr(f:Function, ?name:String, ?pos:Position):Expr`  
Converts a function to an expression, i.e. a local function definition.
- `function func(e:Expr, ?args:Array<FunctionArg>, ?ret:ComplexType, ?params:Array<{ name : String, constraints : Array<ComplexType> }>, ?makeReturn = true):Function`
Builds a function from an expression. Please note that although `params` mirrors haXe syntax, constraints cannot yet be handled by the haXe typer.
- `function toArg(name:String, ?t:ComplexType, ?opt = false, ?value:Expr = null):FunctionArg`  
A shorthand to create function arguments.
- `function getArgIdents(f:Function):Array<Expr>`  
Will extract the argument list of a function as an expression list of identifiers (usefull when writing call-forwarding macros or the like).

###<a name="operation_tools" /> Operation tools

- `function get(o:Binop, e:Expr):Outcome < { e1:Expr, e2:Expr, pos:Position }, MacroError<String>>`  
Attempts to extract a specific binary operation from an expression.
- `function getBinop(e:Expr):Outcome < { e1:Expr, e2:Expr, pos:Position, op:Binop }, MacroError<String>>`  
Attempts to decompose an expression into the parts of a binary operation.
- `function make(op:Binop, e1:Expr, e2:Expr, ?pos:Position):Expr`  
Builds a binary operation. Just syntactic sugar for the `Expr::binOp` listed above. It's often easier to read.

- `function get(o:Unop, e:Expr, postfix:Bool = false):Outcome<{ e:Expr, pos:Position }, MacroError<String>>`  
Attempts to extract a specific unary operation from an expression.
- `function getUnop(e:Expr):Outcome<{ op:Unop, e:Expr, postFix:Bool, pos:Position }, MacroError<String>>`  
Attempts to decompose an expression into the parts of a unary operation.

###<a name="position_tools" /> Position tools

- `function getPos(pos:Position):Position`  
Returns the position itself or `Context.currentPos()` if it's null.
- `function makeBlankType(pos:Position):ComplexType`  
Builds a "blank type", i.e. `Unknown`. Useful when you want to defer work to type inference.
- `function error(pos:Position, error:Dynamic):Dynamic`  
Raises an error at the given position.
- `function errorExpr(pos:Position, error:Dynamic):Expr`  
Returns an expression, the later compilation of which will cause an error to be raised. This will let your macro continue normally unlike `error`, which causes execution to stop and can lead to more errors, because other "processable" code is never transformed to valid Haxe code and the user is burried in tons of error messages.
- `function makeFailure<A, Reason>(pos:Position, reason:Reason):Outcome<A, MacroError<Reason>>`  
Creates a failed `Outcome` associated with the supplied position.
- `function getOutcome< D, F >(pos:Position, outcome:Outcome< D, F >):D`  
Attempts getting the result of the supplied outcome. If it is a failure, it will cause an error at the given position.

## <a name="building">Type Building</a>

Coming soon ... ;)

## <a name="ast">AST building</a>

***
**NOTE:** This feature has been somewhat deprecated with Haxe's [macro reification](http://haxe.org/manual/macros#macro-reification). Although AST.build has some features that macro reification doesn't yet provide, it relies on macro-in-macro which means code build using [it is not eligible for compiler caching](http://haxe.org/manual/macros/advanced?version=15091#impact-of-compiler-cache-on-macros) and will thus lead to significantly increased build duration.

If Haxe's support for macro-in-macro becomes better, further development of this feature might be resumed, but for now it is considered obsolete and only remains for compatibility reason. The rest of Tinkerbell doesn't use this feature any longer.
***

This is probably one of Tinkerbell's most "magic" feature. The class `tink.macro.tools.AST` declares a single macro that is used for macro creation through substitution in expression trees.

Consider this macro:

	@:macro static public function setter(e:Expr, field:String) {
		return AST.build( {
			var tmp = $e;
			function (v) {
				return tmp.eval__field = v;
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