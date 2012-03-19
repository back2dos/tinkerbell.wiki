The `tink_markup` package is [separately available on haxelib](http://lib.haxe.org/p/tink_markup) and deals with generating XML, HTML and DOM-ish structures in general.  

**IMPORTANT NOTE**: Currently the library does no escaping. This feature will be added soon (at least to some extent), but for now *you* have to make sure that you don't break your markup or introduce XSS vulnerabilities.

Currently the library provides a single [EDSL](http://c2.com/cgi/wiki?EmbeddedDomainSpecificLanguage) to generate XMLs. In simpler terms, it can be thought of as a template language, where templates are expressed through haXe expressions embedded in haXe code. The syntax is largely inspired by [haml](http://haml-lang.com/) and its derivatives. 

### Sample usage

Before passing on to the details, here's some sample code to get started, which corresponds to the complete sample from the [haXe template system documentation](http://haxe.org/doc/cross/template).

	class App {
		static function main() {
			// build the data model
			var town = new Town("Paris");
			town.addUser( new User("Marcel",88) );
			town.addUser( new User("Julie",15) );
			town.addUser( new User("Akambo",2) );
			// display it
			tink.markup.Build.fast(
				$div(
					'The habitants of ${$em < town.name} are:',
					$ul < for (u in town.users) 
						$li('${u.name} ', (u.age > 18) ? 'Grown-Up' : (u.age <= 2) ? 'Baby' : 'Young')
				)
			).toString();
		}
	}

And this sample corresponds to the haml example [found on wikipedia](http://en.wikipedia.org/wiki/Haml#Example):

	tink.markup.Build.fast(
		$html(xmlns="http://www.w3.org/1999/xhtml", lang="en",  "xml:lang"="en",
			$head(
				$title('BoBlog'),
				$meta("http-equiv"="Content-Type", content="text/html; charset=utf-8"),
				$link(rel="stylesheet", "href"="main.css", type="text/css")
			),
			$body(
				[$header](
					$h1('BoBlog'),
					$h2('Bob\'s Blog')
				),
				[$content](
					for (entry in entries)
						[entry](
							$h3[title](entry.title),
							$p[date](entry.posted.format('%m/%d/%y')),
							$p[body](entry.body)
						)
				)
			),
			[$footer]($p('All content copyright © Bob'))
		)
	);

### API

The different markup flavors and output mechanics are exposed through `tink.markup.Build`. Currently, there's only one single flavor with two distinct formats:

- `xml`: will generate haXe [`Xml`](http://haxe.org/api/xml) objects
- `fast`: will generate haXe `tink.markup.formats.Fast` objects, defined as this:

        class Fast {
            ///generates the result string into the provided buffer and returns the buffer
            function printTo(buf:StringBuf):StringBuf;
            ///generates the result string
            function toString():String;
        }

### Syntax

- **nodes**: nodes are defined as `$node` which will result in `<node />`. Further modification is achieved through an overloaded call syntax
 - **attributes**: attributes are defined by assignment statements, thus `$node(x=5,y=6)` yields `<node x="5" y="6" />`
 - **children**: children are simply added to the call parameter list of the parent, i.e. `$node($child1, $child2)` yields `<node><child1 /><child2 /></node>`  
 Attributes and children can be combined, i.e. `$node(x=5, $bar)` yields `<node x="5"><bar /></node>`. Also attributes and children are reordered automatically, so `$node($bar, x=5)` will work just the same
- **string literals**: string literals are passed through `Std.format`, i.e. `$node("foo ${5==6} bar")` yields `<node>foo false bar</node>`
- **loops and conditionals**: You can freely combine flow control with attributes and children, as long as the statement only defines children or attributes, i.e. `$ul(for (i in 0...5) $li(i))` is valid, much like `$node(if(flag) x=5 else y=6)` is, but `$node(if(flag) "foo" else bar=6)` on the other hand is not
- **complex statements**: because the template language is embedded into haXe, you can *basically* use arbitrary statements. Please note that usage of blocks and function definitions may currently yield some unexpected behavior
- **shortcuts**:
 - **ids and classes**: they can be noted as `$node[$id.class1.class2.class3]` yielding `<node id="id" class="class1 class2 class3" />` or (as a further shortcut) `[$id.class1.class2.class3]` yielding `<div id="id" class="class1 class2 class3" />`
 - **single children**: the notation `$parent < $child` can be used as a shorthand for single children yielding `<parent><child /></parent>`. Please note that this will *not* work for more than one child.
 - **group attribute copy**: `$node([prop1,prop2]=source)` is a shortcut for `$node(prop1=source.prop1, prop2=source.prop2)`

### Why use it?

- It is currently one of the fastest haXe template engines around - [test with this](https://github.com/back2dos/tinkerbell/blob/master/tests/src/markup/SpeedTest.hx)
- It is directly embedded in your code, i.e. you can use all of haXe's features within the template, such as `using`, switching on enums, or calling pretty much any other haXe code you'd like.
- It is type safe
- Is has a lot of potential for the future. Unlike actual template engines, `tink_markup` isn't designed to produce strings, but happens to do a good job at it. It is intended to generate any kind of tree-ish structures. It is actually intended to become a UI description language like MXML and XAML and to output complex views. While the syntax might take a while getting used to, once you have learned it any new output method will be at your disposal instantly.