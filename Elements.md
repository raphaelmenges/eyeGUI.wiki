All elements can have following attributes:

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| id            | string        | Unique id to fetch element from C++ side  |
| style         | string        | Name of style used for this element and its children  |
| relativescale | percent       | Relative scaling of element |
| border        | percent       | Space between this element and border of provided space |

#### Blank
Placeholder element which is created when a grid cell is undefined or could be used by one if it should be replaced by another element or brick at runtime.

Example:
```XML
<blank id="placeholder"></blank>
```

#### Picture
Simple element to display images in the layout.

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| src           | string        | Relative path to displayed image (png or svg) like "Images/Lena.png" |
| alignment     | string        | _Original_ or _stretched_.  |

Example:
```XML
<picture id="portrait" alignment="stretched" src="Images/Lena.png"></picture>
```
#### Block
Block of solid color. Using background color from chosen style, please take a look at [[Styling|Styling]] for more details. With default styling, a block is invisible.

Example:
```XML
<block style="blocky"></block>
```

#### Grid
Structure to place multiple elements inside a frame. Cells are defined by rows and columns sized using relative scales in percent of available space. Each row can have free count of columns. Size attributes per row and columns are mandatory and must sum to 100% for each row's columns and for the rows itself.

Example:
```XML
<grid>
  <row size="40%">
    <column size="100%">
      <block style="red"></block>
    </column>
  </row>
  <row size="60%">
    <column size="100%">
      <block style="blue"></block>
    </column>
  </row>
</grid>
```

#### Stack

| Attribute       | Type          | Description   |
| --------------- | ------------- | ------------- |
| innerborder     | percent       | Space between stack border and stacked elements |
| relativescaling | string        | _mainaxis_ limits influence of relative scaling only to the main axis of the stack, _bothaxes_ let it impact both dimensions |
| alignment       | string        | _fill_, _center_, _head_ or _tail_ are available |
| padding         | percent       | Usage of available space as padding between stacked elements |
| separator       | percent       | Usage of available space as visible separator between stacked elements |

## Interactive Elements

#### Sensor
Interactive element 

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| icon          | string        | Relative path to displayed icon (png or svg) like "Icons/Arrow.svg" |

#### CircleButton

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| icon          | string        | Relative path to displayed icon (png or svg) like "Icons/Arrow.svg" |
| switch        | bool          | _True_ if button should be a switch or _false_ if button should go up by itself |

#### BoxButton

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| icon          | string        | Relative path to displayed icon (png or svg) like "Icons/Arrow.svg" |
| switch        | bool          | _True_ if button should be a switch or _false_ if button should go up by itself |

#### DropButton

| Attribute     | Type          | Description   |
| ------------- | ------------- | ------------- |
| icon          | string        | Relative path to displayed icon (png or svg) like "Icons/Arrow.svg" |
| space         | percent       | Usage of available space of inner element in frame |