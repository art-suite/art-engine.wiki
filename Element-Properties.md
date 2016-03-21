This page covers the core properties for Art.Engine.Element. Other Element types may have their own custom properties.
### Misc

* **cursor** - set the mouse cursor when mouse is over the element
* **userProperties** - can be set to whatever you want and read back later

### Family

* **children**
* **parent**

### Drawing

* **opacity**
* **compositeMode**
* **clip**

### Events

* **pointerEventPriority**
* **receivePointerEvents**

### Animation

* **animators** (NEW)

Old, possibly going away:

* **animate**
* **childAddedAnimation**
* **childRemovedAnimation**  
* **addedAnimation**
* **removedAnimation**       

### Children Layout Properties

* **childrenLayout**
* **childrenGrid**
* **childrenAlignment**
* **inFlow** 
  - set to true on child to opt-out of parent's children layout
### Geometry Properties

See [[Element Geometry]]

Concrete, Dynamic-Layout Properties:
* **size**
* **location**
* **margin**
* **padding**

Concrete Properties
* **axis**
* **angle**
* **scale**

Concrete/Computed Property
* **elementToParentMatrix**

> SBD-SELF-NOTE: I think I'll split this into two properties: currentElementToParentMatrix and elementToParentMatrix

Computed, readonly properties:
* **currentSize** (concrete)
* **currentLocation** (virtual - computed from elementToParentMatrix and axis)
* **currentPadding** (concrete)
* **currentMargin** (concrete)

Virtual Properties:
* elementToAbsMatrix
* absToElementMatrix
* parentToElementMatrix