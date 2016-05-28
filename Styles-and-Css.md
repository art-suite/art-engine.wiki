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

## SSS - Simplified Style Sheets, a Proposal for replacing CSS

#### CSS Shortcomings

CSS has two major problems:

* It is impossible to debug or reason about because of "cascading."
* Though it reduces repetition in HTML, CSS stylesheets themselves are highly repetitive. CSS has no mechanism for sharing properties among styles.

I have a proposal for dramatically simplifying CSS while enhancing it's core purpose of reducing code repetition. Before I get started, I want to state that I think this is still inferior to the pure-code solution I use in the Art.Suite, but it is close.

#### Extracting CSS from HTML5

Let's start by discarding all of CSS *except* for the properties themselves. All the HTML5 style-attributes that actually effect how a page is presented and interacted with stay. All notions of 'classes,' 'cascading,' and '.css' files is discarded. All that is left is the 'style' property and all those style HTML5 style-attributes.

#### Abstract - the Core Ideas

SSS adds to HTML5 (minus CSS) this minimal set of concepts:

* <style> tags and SSS files
  * both contain zero or more SSS class definitions
* SSS class definitions consist of:
  * a case-insensitive name
  * zero or more style-attributes with values
  * zero or more mixins, which are by-name references to other classes 
* HTML5 element attributes
  * class: zero or more classes specified in their class property (looks just like CSS)
  * style: zero or more style-attributes with values (looks just like CSS)

Computing Styles:

* definition: 'merge' is a special action that takes two or more concrete lists of style-attributes with values and outputs a new list. The current CSS merge rules should suffice. When merging lists, the later lists have priority over the former.
* classes: Each class represents a concrete list of style-attributes. A class may have multiple definitions. All definitions for the same-named class are gather together resolved into a concrete list as follows:
  * merge all-mixins-from-definitions-in-listed-order, all-style-attributes-from-all-definitions-in-listed-order


  * all classes listed are merged together and, combined with the element-type's default style-attributes and style-attributes defined in the style values FULLY define all style-attributes
* all definitions of classes with the same name are merged together
* 

* default styles for HTML5 elements, by type
  * all HTML5 element types are reserved (div, span, a, etc...)
  * every element has a default style
  * you can extend that style by defining a class with the element's type as its name

#### SSS Classes


