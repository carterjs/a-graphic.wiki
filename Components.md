## Properties/Attributes:
* Translation - these values are also used for positioning elements such as ```Rectangle``` and ```Circle```.
  * `x`
  * `y`
* `scale`
* `opacity`
* Pivot - Defines the transformation origin. These values are offsets from the translation/position.
  * `pivotX` - the x value to rotate from
  * `pivotY` - the y value to rotate from
* `rotation` - the rotation in degrees
* `stroke` - the color of the stroke (or "none")
* `strokeWidth`
* `fill` - the color of the fill (or "none")

## Visual Components

* ### Graphic (`<a-graphic`)
  A Graphic must be the outermost component of all Singular graphics to successfully render.
  * `space`\* - the virtual coordinate space. Can be given as dimensions (x,y) or a square side length (x)
  
  _Note that space is **not** a property. It is only an attribute. It sets the `width` and `height` properties._

* ### Circle (`<a-circle>`)
  * `x`
  * `y`
  * `radius`

* ### Group (`<a-group>`)

* ### Line (`<a-line>`)
  * `x1`
  * `y1`
  * `x2`
  * `y2`

* ### Path (`<a-path>`)
  A path contains two or more `Point`s

* ### Point (`<a-point>`)
  Points are used for representing data. They cannot be rendered.
  * `x`
  * `y`

* ### Rectangle (`<a-rectangle>`)
    * `x`
    * `y`
    * `width`
    * `height`

## Behavioral Components

Coming soon...