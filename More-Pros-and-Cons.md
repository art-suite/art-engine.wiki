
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