### Before you continue!

Be sure to read and understand [[Element Geometry]].

### TODO

This page needs diagrams! But the basics are here.

### Definition: Layout

* **Geometry**: Each element's geometry has a set of current values - its "current geometry." You can access these values as follows:
  * `element.currentLocation`
  * `element.currentSize`
  * NOTE: These values cannot be set directly.
* **Layout**: An element's layout describes how its geometry should be computed, and updated based on its parent's **size** and the combined size of its children. You can read and write an elements layout as the following properties:
  * `element.location`
  * `element.size`

### Layout Property Examples

```coffeescript
# elements with location:0 and size == parent.size, the defaults
new Element 
new Element size: ps:1
new Element location: 0, size: ps:1
new Element size: ww:1, hh:1
new Element 
  location: x:0, y:0
  size: ww:1, hh:1

# element with centered within its parent with width == height == 250
new Element 
  axis:.5
  location: ps: .5
  size: 250
new Element 
  axis:.5
  layout: xw:.5, yh:.5
  size: w:250, h:250

# element with location: point(10, 20) and size: point(30, 40)
new Element 
  location: point 10, 20
  size:     point 30, 40
new Element 
  location: x:10, y:20
  size:     w:30, y:40

# element which resizes with children
new Element size: cs: 1
new Element size: wcw: 1, hch: 1
```

### PointLayout: Legal Values for `location` and `size` properties

Size and Location are both PointLayout properties. This means they generate both `x` and `y` values. They can be initialized as a:

* constant layout with fixed values
* dynamic layout expressed as an aribtrary function of parent-size and children-size
* dynamic layout expressed as a set of options

#### Constant Layout Examples

Constant layout values can be anything that is not a function or an object that is legal for an Atomic.Point constructor:

```coffeescript
size: 123           # x = y = 123
size: point 1, 2    # x = 1, y = 2
size: [1, 2]        # x = 1, y = 2
size: "centerRight" # x = 1, y = .5 (named point) 
size: "1, 2"        # x = 1, y = 2
```

#### Dynamic Layout as a Function

```coffeescript
(ps, cs) -> Point or Number
```

Layout is an abitrary function based on ps (parent-size) and cs (children-size) returning a point.
Note, this is the least efficient option UNLESS the function directly returns ps or cs.
Why? Otherwise you are creating new points each time the function is called.

#### Dynamic Layout expressed as an options object

```coffeescript
# NOTE: there are additional aliases listed below

# layoutX = x if isFunction x
x:         (ps, cs) -> Number

# layoutX is the sum of:
x:         k # -> k
xpw:       k # -> k * ps.w
xcw:       k # -> k * cs.w
plus:      k # -> k
ps:        k # -> k * ps.w
cs:        k # -> k * cs.w

# layoutY = y if isFunction y
y:         (ps, cs) -> Number

# layoutY is the sum of:
y:         k # -> k
yph:       k # -> k * ps.h
ych:       k # -> k * cs.h
plus:      k # -> k
ps:        k # -> k * ps.h
cs:        k # -> k * cs.h
```

#### Layout Option Aliases
```coffeescript
w:                        x
h:                        y
wpw:                      xpw
hph:                      yph
wcw:                      xcw
hch:                      ych

width:                    x
height:                   y
width_parentWidth:        xpw
height_parentHeight:      yph
width_childrenWidth:      xcw
height_childrenHeight:    ych

x_parentWidth:            xpw
y_parentHeight:           yph
x_childrenWidth:          xcw
y_childrenHeight:         ych
```
# UPDATED TO THIS POINT (2016-02-01)

### Understanding Layout Property Abbreviated Field Names

What the heck do: **x/xw/ww/hh/ss/ls** etc mean???

The first letter refers to the current element's geometry property you are configuring. For example: **x/xw/xh/xcw/xch** all set the **x** part of the element's location. The valid first-letters are specify layout for the following element properties:

* **x**: location.x
* **y**: location.y
* **w**: size.w (width)
* **h**: size.h (height)
* **s**: size
* **l**: location

The tail of the abbreviation specifies the following ('_' represents the first letter):

* **_**: Constant (multiply * 1)
* **_w**: Multiply by parent.size.w (parent width)
* **_h**: Multiply by parent.size.h (parent height)
* **_cw**: Multiply by total children width
* **_ch**: Multiply by total children height
* **_s**: Multiply by parent.size

All the fields with the same first letter are added up to set that part of the element's geometry. Example:

```
Element
  layout: w: 10, ww: 0.5, wcw: 0.25

# element.size.x = 10 + parent.size.x * 0.5 + childrenSize.x * 0.25
```

> NOTE: Not all first-letter / tail abbreviation combinations are valid. See the [layout property reference](#layout-property-reference) below.

### Layout Property Reference

    primary options:
      x, xw, xh:
        location.x = x + xw * parent.size.w + xh * parent.size.h

      y, yh, yw:
        location.y = y + yh * parent.size.h + yw * parent.size.w

      w, ww, wh, wcw, wch:
        size.w =
          w +
          ww * parent.size.w   + wh  * parent.size.h +
          wcw * childrenSize.w + wch * childrenSize.h

      h, hw, hh, hcw, hch
        size.h =
          h +
          hh * parent.size.h   + hw  * parent.size.w +
          hch * childrenSize.h + hcw * childrenSize.w

    pair-wise shortcuts:
      # v is converted into a point: v = point v
      # v can be a number or a point value
      s:   v  => w:   v.x, h:   v.y
      ss:  v  => ww:  v.x, hh:  v.y
      scs: v  => wcw: v.x, hch: v.y
      l:   v  => x:   v.x, y:   v.y
      ls:  v  => xw:  v.x, yh:  v.y

    sublayout options:
      These options each describe a layout used as a sub-part of the primary layout's calculations.
      All layout options apply, even recursively.

      max
             # sublayout: all layout options apply
             # specifies a maximum layout
             # x, y, width and/or height will never exceed the values computed using the "max" layout
      min
             # sublayout: all layout options apply
             # specifies a minimum layout
             # x, y, width and/or height will never be less than the values computed using the "min" layout

### childrenLayout and inFlow Properties

In addition to the **layout** property, there are two other important layout-related properties:

* **childrenLayout**: options: ["area", "flow", "flowRight", "flowCenter"], default: "area"
* **inFlow**: options: [true, false], default: true

If an element's **childrenLayout** is set to one of the **"flow"** options then all of its children with **inFlow** == true will have their locations set by flowing them much like how text flows.

Children with **inFlow** == false are laid out the same regardless if the parent element's **childrenLayout** is "flow" or not.

### Deprecations

   # the new padding and margin properties make these obsolete
   layout: withinMargin: 10
   layout: within: (sub-layout options)
