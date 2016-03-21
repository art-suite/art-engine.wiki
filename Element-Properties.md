This page covers the core properties for Art.Engine.Element. Other Element types may have their own custom properties.
### Misc

* **key** - user-settable name/key for referencing the element. Same as the *key* in Art.React.
* **cursor** - set the mouse cursor when mouse is over the element
* **userProperties** - can be set to whatever you want and read back later
* **cacheDraw** - if true, attempts to keep a cache of the drawn element. Can be a significant performance enhancement if used judiciously.
* **on** - event handlers map

### Family

* **children**
* **parent**

### Drawing

* **opacity**
* **compositeMode**
* **clip**

### Events

* **pointerEventPriority**
* **receivePointerEvents** - 'never', 'inLogicalArea', 'inPaddedArea', or 'passToChildren' (default: 'inLogicalArea')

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

* **size**
* **location**
* **margin**
* **padding**
* **axis**
* **angle**
* **scale**
* **elementToParentMatrix**

Read-only:
* **currentSize** 
* **currentLocation**
* **currentPadding** 
* **currentMargin**
* **elementToAbsMatrix**
* **absToElementMatrix**
* **parentToElementMatrix**