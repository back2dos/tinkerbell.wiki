***
**NOTE:** this package has become obsolete, because of the Haxe standard library Reflect.getProperty/Reflect.setProperty, which will become even more efficient with the release of Haxe 3, that standardizes accessor names.
***

The `tink_properties` package is [separately available on haxelib](http://lib.haxe.org/p/tink_properties) and allows cross platform property reflection. At it's current state, haXe does not provide this functionality for all platforms. This limitation will be removed in the foreseeable future. For now, you can use `tink_properties`. 

The user-facing API consists of one simple class `tink.reflect.Property`, that allows you to `get` and `set` properties on objects. The necessary information to allow such reflection is transparently compiled into your output on demand, as soon as your project uses `tink.reflect.Property`. 