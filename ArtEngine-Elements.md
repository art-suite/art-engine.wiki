# Basic Elements

### Element

* Base-class of all Elements.
* Useful for grouping and laying out other elements.

### CanvasElement

* Root ArtEngine Element attached to an HTML Canvas element.
* You need exactly one per canvas element.

# Shape Elements

### Rectangle

* draw rectangle. radius property for rounded corners 

### TextElement

* all things text

# Shape-Draw Children

* If a shape has no children, it draws itself (filled with a solid color).
* If a shape has children, it won't draw anything itself. 
* Instead, add one or more of the following children to draw the shape:

### Fill

* fill a shape

### Outline         

* draw a shape's outline

# Filters

* All filters share the same base-class (Filter) with the following purpose:
* On Draw:
  * Take the pixel-data of a parent or grand-parent.
  * Apply a pixel-level filter.
  * Draw the resulting bitmap to screen with a transformation matrix.

### Blur            

### Shadow          

# Specialty Elements

### Bitmap

### RectangleShadow 

* draw a fast shadow in a rectangular shape

### ScrollElement   

* Expects a single child. If the child is bigger than it, 
* it responds to swipe gestures to scroll the child.

### TextInput       

* Synchronizes a dom <input> element overlay for text input.

# Deprecated

* Gradient: Use Fill with appropriate gradient properties
* ParagraphTextElement: Identical to TextElement except a slightly different default layout.
