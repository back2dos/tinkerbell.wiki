By implementing the empty `tink.Tink` interface, it is possible to use a number of metadata tags and other syntactic sugar for a very terse class declaration:

# Accessors

The `@:prop` tag is used to create shorthand accessors on fields. As of now, it skips properties, as well as static and explicitly private fields. Usage:

    class A implements Tink {
        @:prop var a:Float;
        @:prop(Math.max(param, 5)) var b:Float;
        @:prop(b * 2, b = param / 2) var c:Float;
        @:prop(a + b, _) var d:Float;
        @:read var e:Float;
        @:read(a + c) var f:Float;
    }

Compiles to:

    class A implements Tink {
        public var a(get_a, set_a):Float;
        public var b(get_b, set_b):Float;
        public var c(get_c, set_c):Float;
        public var d(get_d, null):Float;
        public var e(get_e, null):Float;
        public var f(get_f, null):Float;

        function get_a():Float  return this.a
        function set_a(param:Float):Float return this.a = param
        function get_b():Float return this.b
        function set_b(param:Float):Int return this.b = Math.max(param, 5)
        function get_c():Float return b * 2
        function set_c(param:Float):Float return { b = param / 2; this.c; }
        function get_d():Float return a + b
        function get_e():Float return this.e
        function get_f():Float return a + c
   }

### The Rules in Detail
* **0 arguments**: When used without arguments, a plain getter and setter will be generated.
* **1 argument**: If 1 argument is given, it is used as the body of the setter. The return value of the expression serves as the new value of the field and as the return value of the setter.
* **2 arguments**: If 2 arguments are given, they serve to construct both a getter and a setter. It is assumed, that with a custom getter, the field as such is actually "virtual". Therefore the generated setter will not assign any value to the field and its return value is determined by accessing the getter.  
Please not however, if the second parameter is merely `_`, then no setter is generated and the field is readonly.
* **Using `@:read` instead**, one can declare readonly fields, with a plain getter, or a custom one, if used with 1 argument.

# Initialization

**This feature is still experimental.**

Tink also allows field initialization during definition. Please note, that this only works for variables, not for properties, since haXe syntax won't allow initialization statements on properties.
Usage:

    class A implements Tink {
          var a:Int = _;
          var b:Int = 5;//initialize with expression
          var c:Int = (6);
    }

Will compile to:

    class A implements Tink {
          var a:Int;
          var b:Int;
          var c:Int;
          public function new(a:Int, ?c:Int = 6) {
                this.a = a;
                this.b = 5;
                this.c = c;
          }
    }

Rules for constructor generation:

* If a constructor is found, the constructor is conserved.
* If the existing constructor is explicitly private or public, it will remain private or public. Otherwise it will become public as soon as any parameter needs to be added
* If no constructor is found, a public empty constructor is created (currently without any super statement). If there is a super-class and the super-class has a constructor, an error is generated.
* All additional arguments are appended to the argument list in order of appearance. 
* All initialization statements are executed in order of appearance and before the existing constructor body (if any exists)