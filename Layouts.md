## Elements
All elements can have following attributes:

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| id            | string        | Unique id to fetch element from C++ side  |
| style         | string        | Name of style used for this element and its children  |
| relativescale | percent       | Relative scaling of element |
| border        | percent       | Space between this element and border of provided space |

##### Blank
Placeholder element which is created when a grid cell is undefined or could be used by one if it should be replaced by another element or brick at runtime.

##### Picture
Simple element to display images in the layout.

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| src           | string        | Relative path to displayed image (png or svg) like "Images/Lena.png" |
| alignment     | string        | _Original_ or _stretched_.  |

##### Sensor
##### CircleButton
##### BoxButton
##### DropButton
##### Block
##### Grid
##### Stack
