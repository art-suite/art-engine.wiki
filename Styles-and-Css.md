CSS consists of two major parts. The first is a whole bunch of new properties for DOM Elements. The second is its namesake, “Cascading Style Sheets.” There are many problems with this abstraction, but the main problem lies in its failure to deliver on its primary goal. The key is to realize what CSS is trying to do. The whole point is to reduce repetition. At first pass it seems CSS achieves this, but when you compare it to the alternative, it becomes clear how terribly it missed the mark.

A popular term for reducing repetition in code is "DRY" - "don't repeat yourself." In programing languages, we have a whole host of tools, refined over decades to achieve this exact goal in the most powerful ways known: functions, objects, modules, arrays, etc... CSS is a terrible abstraction for reducing repetition. It is leaky, non-composable, and global to just name a few problems. These failures which would be universally shunned if they were in a programming language.

The correct way to handle “styles” (i.e. common properties across elements) is to:

- Don’t abstract until you need to (YAGNI).
- Once you have repetition, move the repeated code into a single location and re-use it. 
  - Basically, create a “style” module or class. 
  - As your styles get more complex, you can use functions, composition and inheritance to ensure clean, DRY, maintainable code.
- Repeat as necessary.

ArtEngine has no special support for styles. Instead, you get access to the full power of Javascript, all the Art libraries and any other Javascript library you desire. There is, however, one small feature in ArtReact which makes using "styles" elegant and simple. When constructing a Component or VirtualElement you can pass in more than one properties object. The constructor will merge all the properties together. 

For example:

```coffeescript
{createComponentFactory, TextElement} = require 'art-react'

bodyText = 
  fontFamily: 'sans-serif'
  fontSize: 16

successFontColor = 
  fontColor: 'green'

module.exports = createComponentFactory
  render: ->
    TextElement bodyText, successFontColor,
      text: "Hello, world!"
```

## SSS - Simplified Style Sheets, CSS in an alternate universe

#### CSS Shortcomings

CSS has two major problems:

* It is impossible to debug or reason about because of "cascading."
* Though it reduces repetition in HTML, CSS stylesheets themselves are highly repetitive. CSS has no mechanism for sharing properties among styles.

CSS could have been so much better, so much simpler.

I have a proposal for dramatically simplifying CSS while enhancing it's core purpose of reducing code repetition. Before I get started, I want to state that I think this is still inferior to the pure-code solution I use in the Art.Suite, but it is close.

#### Extracting CSS from HTML5

Let's start by discarding all of CSS *except* the properties themselves. All the HTML5 style-attributes that actually effect how a page is presented and interacted with stay. All notions of 'classes,' 'cascading,' and '.css' files is discarded. All that is left is the 'style' property and all those style HTML5 style-attributes.

#### Abstract - the Core Ideas

SSS adds to HTML5 (minus CSS) this minimal set of concepts:

* style tags and SSS files
  * both contain zero or more SSS class definitions
* SSS class definitions consist of:
  * a case-insensitive name
  * zero or more style-attributes with values
  * zero or more mixins, which are by-name references to other classes 
* HTML5 element attributes
  * class: zero or more classes specified in their class property (looks just like CSS)
  * style: zero or more style-attributes with values (looks just like CSS)

Computing Styles:

```coffeescript
###
Takes many style-maps and merges them down to one. Right-most 
style-maps have priority. Merge styles using the same rules 
as CSS.
###
merge = (styleMaps...) -> styleMap
```

* classes: Each class represents a concrete list of style-attributes. A class may have multiple definitions. All definitions for the same-named class are gathered together resolved into a concrete list as follows:
  * merge 
    - all mixed in classes from all definitions in source-order
    - the style-map from each definition in source-order
* Elements: Each HTML element has a concrete style-map which is resolved as follows:
  * If the element's class property is not set or blank, it is set to the class for the element's type.
  * merge
    - the default style values for the element's type
    - the style-map for each class in source-order
    - the style property's style-map

Default Styles for Elements:

* Each element has a default class which is the same name as the element type
* These Element-Type-Styles can be extended just like any other class.
* Given the rules above, note how this applies:
  * `<div/>` style-map is the `div` class with any extensions
  * `<div class='foo'/>` style-map is the default style-map for `div` merged with class `foo`
  * `<div class='div foo'/>` style-map is the `div` class with extensions merged with class `foo`

#### SSS Classes


