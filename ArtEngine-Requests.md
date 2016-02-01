# Jason

* layout functions and string equations (planned: see checked-in, but unused PointLayout class)
* verbose layout keys as well as the abbreviations: "ss" vs "sizeParentSize"
* overflow: "ellipsis"
* gradient repeat option:
```coffeescript
# 10 candy-stripes (5 red, 5 white)
# NOTE - n goes from 0 to 1 before repeat - repeat rescales to fit the N repetitions
Fill repeat: 5, colors: [
  {n: 0.0,  c: "#f00"}
  {n: 0.5,  c: "#f00"}
  {n: 0.5,  c: "#fff"}
  {n: 1.0,  c: "#fff"}
]
```