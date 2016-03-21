### Why ArtEngine?

No native framework is available cross platform. Javascript is the only language that runs in a web browser. That leaves only two options: use the DOM as the UI framework or do it from scratch using the HTMLCanvas. The ArtEngine is based on the latter.

##### ArtEngine
* Designed for apps
* Clean, simple, modern feature-set
* Elements are proper modules. Each Element fully encapsulates all its descendants.
* Layout is powerful, predictable and extensible.
* Styles can be implemented with the full range of powerful Javascript/Coffeescript abstractions.
* Drawing is designed for the graphic designer. It is powerful, efficient, extensible, and provides full access to the underlying Canvas/WebGL toolkit.
* Element properties can be strings, numbers, arrays, JSON-structures or custom types like Art-Atomics.
* Entire apps can be written in pure, syntax-light CoffeeScript.

##### vs HTML/DOM/CSS
* Designed for documents
* Contains decades of obsolete features
* Elements are leaky. Any element can escape all its enclosing elements. Any element's layout can effect all parent or children elements without parents or children having any say.
* Layout is unpredictable and not extensible.
* CSS Styles are leaky, limited, and non-extensible
* Drawing is not extensible.
* Element properties must all be strings
* Requires three syntax-heavy "languages" to program: HTML, CSS, Javascript
