Everything in ArtEngine centers around Elements. In particular, all Elements inherit from `Art.Engine.Core.Element`. For short, it's just called an *Art Element* much like a *Dom Element* or, even shorter, just *Element*.

### Art Element Properties

##### **axis**

The axis is an Atomic.Point value. When set it accepts one of several pre-defined keywords or any valid input to the `Point.point()` method.

Keywords:

```coffeescript
topLeft:      point 0  ,  0
topCenter:    point 0.5,  0
topRight:     point 1  ,  0
leftCenter:   point 0  ,  0.5
centerCenter: point 0.5,  0.5
rightCenter:  point 1  ,  0.5
bottomLeft:   point 0  ,  1
bottomCenter: point 0.5,  1
bottomRight:  point 1  ,  1
```