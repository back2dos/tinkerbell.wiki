Tinkerbell is a general purpose library for haXe with two core missions:

- greatly facilitate macro programming<sup>*</sup>
- leverage the macro system to provide robust, type safe and cross-platform solutions to common problems

<sup>*</sup> If you are having trouble getting started with macro programming at all, [this tutorial by Simon](http://code.google.com/p/hx-macro-examples/wiki/CompileTimeTemplates) is exactly what you're looking for.

### Personal Note

Many great things are named after someone great. I name this library after my own personal Tinkerbell, in the hope that it will become just as great one day.

This library is for all those haXe programmers who share the belief, that programming should always feel a bit like wielding arcane magic. Maybe a little pixie dust can help with that.

### Structure and features

Tinkerbell is comprised of several parts, each with a specific scope and separately available on [haxelib](http://lib.haxe.org/).

Currently these include:

- [`tink_properties`](wiki/tink_properties) - cross platform property reflection (obsolete with Haxe 2.10+)
- [`tink_core`](wiki/tink_core) - core utilities
- [`tink_macros`](wiki/tink_macros) - the ultimate macro utility belt
- [`tink_markup`](wiki/tink_markup) - fully loaded template language
- [`tink_lang`](wiki/tink_lang) - a syntactic sugar bowl
- [`tink_collections`](wiki/tink_collections) - a collection of collections
- [`tink_reactive`](wiki/tink_reactive) - reactive programming framework


This list is sorted by dependency, i.e. there is dependency among these parts, but an item never depends on the items listed below it.