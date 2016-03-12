
### What is the ArtEngine?

The Art.Engine itself is the UI framework. It is roughly equivalent to the DOM. It primarily handles drawing the screen, laying out, animation and events.

> Designer-oriented, extensible, composable app framework for Web and Mobile.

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

### ArtEngine.Wiki TOC

* [[Element Geometry]]
* [[Element Layout]]
* [[Element]]
* [[Elements]]
* [[Events]]
* [[Dev Tools]]
* [[More Pros and Cons]]

### Where to Start

Though you can write apps in the ArtEngine directly, the preferred method is to use ArtReact and ArtFlux. To get started, follow the instructions for the ArtReact Boiler Plate app: 

* https://github.com/Imikimi-LLC/art-react-boiler_plate

Since the documentation is far from complete at this time, we recommend learning directly from the code. All the Art* libraries are well tested. Running and examining their tests is the most definitive documentation. 

A more example-based way to learn about the Art-Apps is to look at the ArtEngine and ArtReact demos:

* https://github.com/Imikimi-LLC/art-engine-demos
* https://github.com/Imikimi-LLC/art-react-demos

Last, you can just dive in and start an app. A good place to start is to clone the ArtReact boiler-plate application:

* https://github.com/Imikimi-LLC/art-react-boiler_plate
