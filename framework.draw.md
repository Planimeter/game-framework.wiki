## framework.draw()
Called each frame to draw to the window

If the `framework.graphics` module is not loaded, this callback is not called.
This behavior can be used to create dedicated servers.

### Usage
```lua
function framework.draw()
	framework.graphics.print( "Hello World!", 400, 300 )
end
```
