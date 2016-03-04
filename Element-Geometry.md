
### Basic Geometry

Each element represents a rectangular[(1)](#footnotes) area. In the basic case, an element's area is expressed as two point properties: **location** and **size**. 

* **location** specifies the location of the upper-left-corner of an element relative to the parent's upper-left-corner. 
* **size** specifies the distance from the upper-left-corner of an element to its lower-right-corner.

![element geometry](https://raw.githubusercontent.com/wiki/Imikimi-LLC/art-engine/diagrams/geometry.png)


### Location and Axis

A third point property, **axis** can be used to shift the element's area proportionally to its **size**. By default **axis** is set to the upper-left-corner or point(0, 0). That is the basic case in the diagram above. However, if the **axis** is set to the center of the element, point(.5, .5), then the **location** property effectively specifies where the center of the element will be in the parent-space: 

![](https://raw.githubusercontent.com/wiki/Imikimi-LLC/art-engine/diagrams/axis_and_location.png)

![](https://raw.githubusercontent.com/wiki/Imikimi-LLC/art-engine/diagrams/common_axis_values.png)
> NOTE: If the x and y values for **axis** are different, you need to create a point object. For example, the top-center axis shown above needs to be: **axis: point 0, .5**

#### New! Named Points Make Specifying the Common Axis' Easy

```coffeescript

# diagram of the common named-points

 'topLeft'------'topCenter'--------'topRight'
     |                                 |
     |                                 |
'centerLeft'   'centerCenter'     'centerRight'
     |                                 |
     |                                 |
'bottomLeft'---'bottomCenter'-----'bottomRight'

# Values for each named-point:
topLeft:      point 0,   0
topCenter:    point 1/2, 0
topRight:     point 1,   0
centerLeft:   point 0,   1/2
centerCenter: point 1/2, 1/2
centerRight:  point 1,   1/2
bottomLeft:   point 0,   1
bottomCenter: point 1/2, 1
bottomRight:  point 1,   1

# Additional named-point aliases:
left:         topLeft
top:          topLeft
center:       topCenter
right:        topRight
bottom:       bottomLeft
```

### Scale, Angle and Axis

Two other properties are affected by the **axis**. 

* **scale** is another point property. Its default values is point(1, 1). You can change the scale of an element and all its contents by changing its **scale** property. **scale** = 2 will double its size. **scale** = .5 will half it.
* **angle** is a number in radians. With it you can rotate an element. **angle** = Math.PI will rotate it 180 degrees. **angle** = Math.PI/2 will rotate it 90 degrees counter-clockwise.

Both **scale** and **angle** perform their transforms centered on the element's **axis**:

![](https://raw.githubusercontent.com/wiki/Imikimi-LLC/art-engine/diagrams/scale_angle_axis.png)

### elementToParentMatrix - The REAL Geometry Story

> NOTE: This needs updating. location, scale and angle are all now concrete. You can EITHER set `location, scale, angle and axis` OR `elementToParentMatrix`. `location and size` are both 2d-layout properties which generate the read-only, concrete properties: currentLocation and currentSize.

Most of the properties we've discussed so far are actually **virtual properties**. **location**, **scale** and **angle** are all virtual. **size** and **axis** are **concrete properties**. They are stored, without any interpretation, directly in the element. 

You can get and set **location**, **scale** and **angle**, but they aren't actually stored in the Element. All three are derived from a combination of **axis** and another concrete property: **elementToParentMatrix**. This property can store an arbitrary 2D, linear matrix as an instance of Atomic.Matrix. Assuming **axis** is 0, you can set the **location** of an element by setting **elementToParentMatrix** = Matrix.translate(desiredLocation). Note this also sets **angle** to 0 and **scale** to 1.

```coffeescript
# setting elementToParentMatrix given: axis, size, scale, angle and location
element.elementToParentMatrix = Matrix
  .translate(axis.mul(size).neg)
  .scale(scale)
  .rotate(angle)
  .translate(location)
```

Normally, elementToParentMatrix is generated from currentLocation, currentSize, axis, angle and scale, but it can be set directly. Doing so causes location, angle, and scale to be ignored. Setting any of those three properties later will cause the manually-set elementToParentMatrix property to be discarded. 

### Geometry Property Summary

Dynamic Layout Properties:
* **size**
* **location**

Concrete, non-Dynamic Properties
* **axis**[(2)](#footnotes)
* **angle**
* **scale**

Concrete and Computed Properties
* **elementToParentMatrix**

> SBD-SELF-NOTE: I think I'll split this into two properties: currentElementToParentMatrix and elementToParentMatrix

Computed, readonly properties:
* **currentSize** (concrete)
* **currentLocation** (virtual - computed from elementToParentMatrix and axis)

### logicalArea vs paddingArea vs drawArea

* **drawArea**: the rectangle that exactly covers all pixels touched by **draw**. Could be smaller or larger than **logicalArea**
* **logicalArea**: rectangle determined by **@location**, **@axis** and **@size**. Area used by parent's flow and parent layout's "childrenSize". Not affected by **@padding**
* **paddingArea**: **logicalArea** reduced/expanded by positive/negative @padding respectively. Children use this area for layout.

### DOC TODO

* **@padding**
* **@margin**

### Footnotes

1. Technically, each element represents a *trapezoidal* area. The 2D linear transformation matrix property **elementToParentMatrix** supports translation, rotation, scaling and *skewing*.
2. The **axis** property is *only* used when getting and setting **location**, **angle** or **scale** properties. It does not actually effect an element's geometry except for when one of those three virtual-properties are set.