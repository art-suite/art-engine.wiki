### ArtEngine TOC

* [[Element Geometry]]
* [[Element Layout]]
* [[Element]]
* [[Elements]]
* [[Events]]
* [[Dev Tools]]

# Why ArtEngine?

HTML vs ArtEngine

##### HTML/DOM/CSS
* Based on Web standards
* Designed for documents
* Contains decades of obsolete features
* Elements are leaky. Any element can escape all its enclosing elements. Any element's layout can effect all parent or children elements without parents or children having any say.
* Layout is unpredictable and not extensible.
* CSS Styles are a leaky, limited, and non-extensible abstraction
* Drawing is not extensible.
* Requires three syntax-heavy "languages" to program: HTML, CSS, Javascript

##### ArtEngine
* Based on Web standards
* Designed for apps
* Clean, simple, modern feature-set
* Elements are proper modules. Each Element fully encapsulates all its descendants.
* Layout is powerful, predictable and extensible.
* Styles can be implemented with the full range of powerful Javascript/Coffeescript abstractions.
* Drawing is designed for the graphic designer. It is powerful, efficient, extensible, and provides full access to the underlying Canvas/WebGL toolkit.
* Entire apps can be written in pure, syntax-light CoffeeScript.

# Where to Start

Though you can write apps in the ArtEngine directly, the preferred method is to use ArtReact and ArtFlux. To get started, follow the instructions for the ArtReact Boiler Plate app: 

* https://github.com/Imikimi-LLC/art-react-boiler_plate

Since the documentation is far from complete at this time, we recommend learning directly from the code. All the Art* libraries are well tested. Running and examining their tests is the most definitive documentation. 

A more example-best way to learn about the Art-Apps is to look at the ArtEngine and ArtReact demos:

* https://github.com/Imikimi-LLC/art-engine-demos
* https://github.com/Imikimi-LLC/art-react-demos

# More Pros and Cons: HTML vs ArtEngine

### CSS and Styles

CSS consists of two things. The first is whole bunch of new properties for DOM Elements. The second is its namesake, “Cascading Style Sheets.” There are many problems with this abstraction. Rather than dwell on them, I think the key is to realize what CSS is trying to do. Its whole point is to reduce repetition. In other words, DRY. In programing languages, we have a whole host of tools that have been refined over decades to achieve this exact goal in the most powerful ways known: functions, objects, modules, arrays, etc... The correct way to handle “styles” (i.e. common properties across elements) is to:

- Don’t abstract until you need to (YAGNI).
- Once you have repetition, move the repeated code into a single location and re-use it. Basically, create a “style” module.
- Repeat as necessary.

With the ArtEngine there is no special support for styles. Instead, you can trivially abstract your commonly used properties using all the power of Javascript functions, objects and more.

### Cons to writing Apps purely in ArtEngine

There are small shortcomings in the current implementation which will be fixed over time. I'm going to skip those here. There are a few core shortcomings which cannot be easily overcome which you should be aware of:

From the browsers point of view, there is not text on the page. This means users cannot search for text within the page nor select and copy text from the page. The latter is more of a mixed blessing. Even the best of sites have failed to correctly disable text selecting resulting in odd states when a user accidentally click-drags a random part of the screen.

Both of these shortcomings can be solved within an ArtEngine app with a custom search or custom text-copy features. However, we no longer get those features for free. Note that Google Docs implements custom in-page search which replaces the browser native search.

From any web-spider's point of view your app also doesn't contain any text. This means Google search cannot index your site without certain additional steps. The programatic answer is for your web-server to generate a drastically simplified version of your page in HTML which contains the important text for Google's spider. However honest and non-manipulative this is, Google's spider may not like being fed specially generated content. I believe there is an answer here. I will update as we find it. -SBD