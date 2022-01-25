# Elements

## Base Element
An element is just a table that has all of the necessary attributes and methods for the Element system to use for user interaction and rendering.
There are some key things that an element needs and some things that are exposed for end users to hook into. Lets go over the core of an element. Buttons and Inputs have some extra functionality and behaviors so we will get into those inside of there sections

### Constructing an element
An element has a bunch of defaults to the point that nothing can be passed into the constructor besides the tag and we will still get an element. though it wouldn't be visible or have any size. here are some of the things an element constructor can accept
#### Creating an element
```lua
local document = require "beastcraft".document
local element = document.createElement("div",{},"non-required text")
```
### tag
This is the element type. 
#### props
props is a table of all the properties of the element such as
* id -- This is a unique 
### text

## Button
### Requiring
```lua
require "beastcraft".ui.div
```