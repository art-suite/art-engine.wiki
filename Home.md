### What is the Art-Suite?

A collection of tools, primarily ArtEngine, ArtReact and ArtFlux, with following two main goals:

1. One platform for writing Apps across the Web, Mobile-Web and 'native' Apps.
2. Maximize developer productivity.

Sub goals include:

* designer-oriented
* minimize code (measured in tokens)
* maximum extensibility at all levels

The Suite consists of many libs that work together such as:

* [Art.Foundation](https://github.com/Imikimi-LLC/art-foundation/wiki) - standard lib for javascript/coffeescript
* [Art.Atomic](https://github.com/Imikimi-LLC/art-atomic/wiki) - point, rectangle, color, etc... classes
* [Art.Canvas](https://github.com/Imikimi-LLC/art-canvas/wiki) - HTMLCanvas and WebGL abstractions
* [[Art.Engine]] - UI framework: drawing, layout, animation and events
* [Art.React](https://github.com/Imikimi-LLC/art-react/wiki) - React-style app development
* [Art.Flux](https://github.com/Imikimi-LLC/art-flux/wiki) - Shared and Remote data management

### What is the ArtEngine?

The Art.Engine itself is the UI framework. It is roughly equivalent to the DOM. It primarily handles drawing the screen, laying out, animation and events.

> Designer-oriented, extensible, composable app framework for Web and Mobile.

### Why ArtEngine?

HTML vs ArtEngine

Both are based on Web standards.

##### ArtEngine
* Designed for apps
* Clean, simple, modern feature-set
* Elements are proper modules. Each Element fully encapsulates all its descendants.
* Layout is powerful, predictable and extensible.
* Styles can be implemented with the full range of powerful Javascript/Coffeescript abstractions.
* Drawing is designed for the graphic designer. It is powerful, efficient, extensible, and provides full access to the underlying Canvas/WebGL toolkit.
* Element properties can be strings, numbers, arrays, JSON-structures or custom types like Art-Atomics.
* Entire apps can be written in pure, syntax-light CoffeeScript.

##### HTML/DOM/CSS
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

### Where to Start

Though you can write apps in the ArtEngine directly, the preferred method is to use ArtReact and ArtFlux. To get started, follow the instructions for the ArtReact Boiler Plate app: 

* https://github.com/Imikimi-LLC/art-react-boiler_plate

Since the documentation is far from complete at this time, we recommend learning directly from the code. All the Art* libraries are well tested. Running and examining their tests is the most definitive documentation. 

A more example-based way to learn about the Art-Apps is to look at the ArtEngine and ArtReact demos:

* https://github.com/Imikimi-LLC/art-engine-demos
* https://github.com/Imikimi-LLC/art-react-demos

Last, you can just dive in and start an app. A good place to start is to clone the ArtReact boiler-plate application:

* https://github.com/Imikimi-LLC/art-react-boiler_plate

### More Pros and Cons: HTML vs ArtEngine

##### CSS and Styles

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

##### Cons to writing Apps purely in ArtEngine

There are small shortcomings in the current implementation which will be fixed over time. I'm going to skip those here. There are a few core shortcomings which cannot be easily overcome which you should be aware of:

(1) From the browsers point of view, there is no text on the page. The entire page is just one big HTMLCanvas element. This means users cannot search for text within the page nor select and copy text from the page. The latter isn't entirely bad. Even the best of sites fail to correctly disable text selecting resulting in odd states when a user accidentally click-drags a random part of the screen.

Both these no-text shortcomings can be solved within an ArtEngine app via custom search and custom text-copy features. However, we no longer get those features for free. Note that Google-Docs implements custom in-page search which replaces the browser native search, so we aren't alone in solving this problem.

(2) From any web-spider's point of view your app also doesn't contain any text. This means Google search cannot index your site without certain additional steps. The programatic answer is for your web-server to generate a drastically simplified version of your page in HTML which contains the important text for Google's spider. However honest and non-manipulative this is, Google's spider may not like being fed specially generated content. I believe there is an answer here. I will update as we find it. -SBD