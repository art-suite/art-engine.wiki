# Basic Elements

### Element

* Base-class of all Elements.
* Useful for grouping and laying out other elements.

### CanvasElement

* Root ArtEngine Element attached to an HTML Canvas element.
* You need exactly one per canvas element.

# Shape Elements

### RectangleElement

* draw rectangle. radius property for rounded corners 

### TextElement

* all things text

### ShapeElement

* allows you to describe a custom vector shape to present on screen.

# Shape-Draw Children

* If a shape has no children, it draws itself (filled with a solid color).
* If a shape has children, it won't draw anything itself. 
* Instead, add one or more of the following children to draw the shape:

### FillElement

* fill a shape

### OutlineElement        

* draw a shape's outline

# Filters

* All filters share the same base-class (Filter) with the following purpose:
* On Draw:
  * Take the pixel-data of a parent or grand-parent.
  * Apply a pixel-level filter.
  * Draw the resulting bitmap to screen with a transformation matrix.

### BlurElement          

### ShadowElement     

# Specialty Elements

### BitmapElement

* Draw an image on screen.
* The image can be provided in many ways:
  - source: URL 
  - bitmap: HTMLImageElement
  - bitmap: Art.Canvas.Bitmap
* Supports several layoutModes and the ability to specify a focus for flexible clipping and zooming.

### PagingScrollElement   

* Add children, watch them scroll!

This element is powerful in that it supports an easy way to scroll through an infinite amount of content.

### TextInputElement       

* Synchronizes a dom <input> element overlay for text input.
