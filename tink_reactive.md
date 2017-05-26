The `tink_reactive` package provides facilities for reactive programming and [is separately available on haxelib](http://lib.haxe.org/p/tink_reactive).

As of now, `tink_reactive` allows binding arbitrary expressions to either by `using tink.reactive.bindings.BindingTools;`:

- a function (that will be called if the watched expression changes):

        someFunction.bind(watchedExpression);

- a property of an object (that will be updated if the watched expression changes)

        someObject.bind(targetFieldName, watchedExpression);

- ... more to come

## Bindable Collections

Currently, `tink_reactive` offers two basic bindable collections:

### BindableArray

This looks pretty much like an `Array`. However, since Haxe doesn't allow implementing array access, you will have to use `get`/`set` to access entries by key.  
You can pass an arbitrary `Array` to the constructor to initialize a non-empty collection. Please note that the argument is not cloned, so direct changes to it will affect the `BindableArray` as well, but will fail to propagate the change. Unless you know exactly what you're doing, you shouldn't touch the `Array` afterward, or consider passing a copy every time.

### BindableMap

This class represents a bindable adapter around a [`Map`](tink_collections), while implementing the same interface. You have to pass a `Map` upon construction and you should not modify it directly, because it can lead to unexpected results, much like with `BindableArray`.

## The underlying mechanism

The binding mechanism consists of three distinct layers, with these tasks:

1. intercepting source changes
2. propagating those changes
3. updating the site accordingly

### Change interception

Because runtime modification of a given object is not possible across all haXe targets, in order to intercept changes on that object, the object must in fact notify us of such changes. This sounds like a lot of work, but as an extension to `tink_lang`, we can use the `@:bindable` metadata to let tink generate the necessary code. To those familiar with AS3, you will find this to be similar to `[Bindable]`. Here's an example:

     class Person implements tink.lang.Cls {
          @:bindable var firstName:String = "John";
          @:bindable var lastName:String = "Smith";
          public function new() {
          }
     }

Future versions will include additional mechanisms to make changes interceptable.

### Change propagation

This little section covers some internals, so you're safe to skip it if you wish.

Change propagation is done by the heart of this package: `tink.reactive.bindings.Binding`
A binding is given a function that evaluates the expression to be watched. When the `Binding` calls this function to recalculate the value, all bindable members subscribe that binding to the next change occurring on them (currently this is global - which is not bad per se, but definitely not thread safe). Subsequent change on them will thus cause reevaluation of the binding.

### Site update

There's two different update mechanisms:

1. **Property based bindings**: This means that the source is bound to a property of the site directly. This is done using `tink.reactive.bindings.Binding.Link`. There is only ever a single `Link` per property for a given site. This prevents conflicts, where two distinct bindings try to update the same property on the same site.
2. **Source based bindings**: In this case, the site expects a source, which is either of both interfaces defined in `tink.reactive.Source`:

        interface Source<T> {
            var value(get_value, null):T;
            function unwatch(handler:Void->Void):Void;
            function watch(handler:Void->Void):Void;
        }
        interface Editable<T> implements Source<T> {
            var value(get_value, set_value):T;
        }

The latter stands for a source expression, that is editable. An example use case for this is when you bind a source to a ui widget that allows editing, such as a text input, checkbox or slider. The core difference of this approach is, that the binding is given to the site abstracted as such a `Source` or `Editable`, whereby the site itself has control over when it gets updated.