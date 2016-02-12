### ArtEngine TOC

* [[Element Geometry]]
* [[Element Layout]]
* [[Element]]
* [[Elements]]
* [[Events]]
* [[Dev Tools]]

# Why ArtEngine?

DOM vs ArtEngine

### Layout

##### CSS/HTML/DOM
* Based on Web standards
* Designed for documents
* Contains decades of obsolete features
* Elements are leaky. Any element can escape all its enclosing elements. Any element's layout can effect all parent or children elements without parents or children having any say.
* Layout is unpredictable and not extensible.
* CSS Styles are a leaky, limited, and non-extensible abstraction
* Drawing is not extensible.

##### ArtEngine
* Based on Web standards
* Designed for apps
* Clean, simple, modern feature-set
* Elements are proper modules. Each Element fully encapsulates all its descendants.
* Layout is powerful, predictable and extensible.
* Styles can be implemented with the full range of powerful Javascript/Coffeescript abstractions.
* Drawing is designed for the graphic designer. It is powerful, efficient, extensible, and provides full access to the underlying Canvas/WebGL toolkit.

### A Note on CSS and Styles

CSS consists of two things. The first is whole bunch of new properties for DOM Elements. The second is its namesake, “Cascading Style Sheets.” There are many problems with this abstraction. Rather than dwell on them, I think the key is to realize what CSS is trying to do. Its whole point is to reduce repetition. In other words, DRY. In programing languages, we have a whole host of tools that have been refined over decades to achieve this exact goal in the most powerful ways known: functions, objects, modules, arrays, etc... The correct way to handle “styles” (i.e. common properties across elements) is to:

- Don’t abstract until you need to (YAGNI).
- Once you have repetition, move the repeated code into a single location and re-use it. Basically, create a “style” module.
- Repeat as necessary.