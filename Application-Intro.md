# Minimal Requires
## Beastcraft Require
All the methods you'll need are exposed when you require "beastcraft" just like this
```lua
local beastcraft = require "beastcraft"
```
## Document Body
If you want to take advantage of a root element that has already been created you can just require the document body and use that to render your applications main component. Here is what a general application main.lua file would consist of
```lua
--[[startup.lua]]--
local document = require "beastcraft".document
local renderDom = require "beastcraft".ui.renderDom
local App = require "src.app"
renderDom(App,document.body)
```
