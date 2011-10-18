By implementing the empty `tink.Tink` interface, it is possible to use a number of metadata tags and other syntactic sugar for a very terse class declaration:

# Accessors

The `@:get` and `@:set` tags are used to create shorthand accessors on fields. As of now, they are completely omitted on properties and functions, private and static fields (and are left as regular metadata).

## Usage Example:

    class A implements Tink {
        @:get var a:Int;
        @:set var b:Int;
        @:get(b * 2) var c:Int;
        @:set(Math.max(0, param)) var d:Float;
        @:get(a + 1) @:set(a = param -1) var e:Int;
    }

Compiles to:

    class A implements Tink {
        public var a(get_a, null):Int;
        public var b(default, set_b):Int;
        public var c(get_c, null):Int;
        public var d(default, set_d):Float;
        public var e(get_e, set_e):Int;

        function get_a():Int { return a; }
        function set_b(param:Int):Int { return b = param; }
        function get_c():Int { return b * 2; }
        function set_d(param:Float):Float { return d = Math.max(0, param); }
        function get_e():Int { return a + 1; }
        function set_e(param:Int):Int { return (a = param - 1); }
    }

## The Rules in Detail
### Using @:get
Use to generate getter. If used with one parameter, that parameter will be returned by the getter, if used without parameters, it will generate a default getter.
### Using @:set
Use to generate setter. If used without parameter, a default setter is generated. If used with one parameter, it will be used as setter implementation. For the sake of code deduplication, an assignment to the field is generated in a number of cases:

1. If the expression itself is not an assignment, i.e. if it is an assignment in itself, then the expression is not automatically assigned to the corresponding field (compare d and e). This can be circumvented by placing the expression in parentheses.
2. Another way to achieve this is to use `@:vset` (as in virtual) instead of `@:set`. Then no assignment will be generated in such a case.

### Resulting Access
The four possible combinations will result in the following access:

1. Without tags, the field is left untouched.
2. `@:get var field:T` only will result in `public var field(get_field, null):T`
3. `@:set var field:T` only will result in `public var field(default, set_field):T`
4. `@:get @:set var field:T` will result in `public var field(get_field, set_field):T`

### The @:access shortcut
Shorthand for `@:get` and `@:set`. Usage:

1. `@:access` yields `@:get @:set`
2. `@:access(p1)` yields `@:get @:set(p1)`
3. `@:access(p1, p2)` yields `@:get(p1) @:set(p2)`

You can also use `@:vaccess` to generate `@:get` and `@:vset` correspondingly.

# Initialization

...