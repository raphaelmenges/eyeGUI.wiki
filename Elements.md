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

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| icon          | string        | Relative path to displayed icon (png or svg) like "Icons/Arrow.svg" |

##### CircleButton

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| icon          | string        | Relative path to displayed icon (png or svg) like "Icons/Arrow.svg" |
| switch        | bool          | _True_ if button should be a switch or _false_ if button should go up by itself |

##### BoxButton

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| icon          | string        | Relative path to displayed icon (png or svg) like "Icons/Arrow.svg" |
| switch        | bool          | _True_ if button should be a switch or _false_ if button should go up by itself |

##### DropButton

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| icon          | string        | Relative path to displayed icon (png or svg) like "Icons/Arrow.svg" |
| space         | percent       | Usage of available space of inner element in frame |

##### Block
##### Grid
##### Stack