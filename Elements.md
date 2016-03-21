### Basic Elements

* [[Element]]
* [[CanvasElement]]

### Shape Elements

* [[RectangleElement]]
* [[TextElement]]
* [[ShapeElement]]

##### Children of Shape Elements

* If a shape has no children, it draws itself (filled with a solid color).
* If a shape has children, it won't draw anything itself. 
* Instead, add one or more of the following children to draw the shape:

### Shape-Draw Elements

* FillElement
* OutlineElement        

### Filters

* All filters share the same base-class (Filter) with the following purpose:
* On Draw:
  * Take the pixel-data of a parent or grand-parent.
  * Apply a pixel-level filter.
  * Draw the resulting bitmap to screen with a transformation matrix.

* [[BlurElement]]
* [[ShadowElement]]

### Other Elements

* [[BitmapElement]]
* [[PagingScrollElement]]
* [[TextInputElement]]
