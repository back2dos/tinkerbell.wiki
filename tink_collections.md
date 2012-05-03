The `tink_collections` package is [separately available on haxelib](http://lib.haxe.org/p/tink_collections) and contains a number of general purpose datastructures.  

## Maps

All maps reside in the `tink.collections.maps` package and are implementors of the following interface:

	interface Map<K, V> {
		function get(k:K):Null<V>;
		function set(k:K, v:V):V;
		function exists(k:K):Bool;
		function remove(k:K):Bool;
		function keys():Iterator<K>;
		function iterator():Iterator<V>;
	}

### Key types

There are implementations for all key types:

- IntMap - for integer keys
- StringMap - for string keys
- ObjectMap - for anonymous objects, class instances and enum values 
- FunctionMap - for function values
- AnyMap - for all keys

Notes:

- There are plans to provide maps for all keytypes in the standard library, which is likely to render these maps obsolete
- Values used as keys in an `ObjectMap` will not work with Haxe serialization on js and flash8
- `ObjectMap` will use physical equality for enum values, which might not be desired
- `FunctionMap` has linear cost on neko and cpp
- `AnyMap` is relatively slow, because it must perform runtime type checks on the keys
- to write your own maps, you might want to look into `tink.collections.maps.abstract` where you will find three base classes to build on

### MapTools

`MapTools` provide a couple of helpers to deal with maps, most notably the `zip` macro:

	using tink.collections.maps.MapTools;
	
	[1, 2, 3].zip(['1', '2', '3']);//yields an IntMap<String>

The API however is not final yet.

## Queues

All queues reside in the `tink.collections.queues` package and are implementors of the following interface:

	interface Queue<T> {
		function add(item:T):Void;
		function isEmpty():Bool;
		function get():T;
	}

### ArrayQueue

Currently, there is one basic implementation as provided by `ArrayQueue`, which uses the underlying `Array` cyclically, so all operations come at linear cost.

### UniqueQueue

A `UniqueQueue` is a mere composition of a suitable `Queue` and `Map`, the `Map` being used to distinguish different values. Therefore the `Map` should be empty in the beginning (i.e. a call to `exists` should yield `false` for all keys). OTOH hand this means you can do some filtering by not satisfying this assumption.