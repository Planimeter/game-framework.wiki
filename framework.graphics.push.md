## framework.graphics.push( mode )
Pushes a transformation onto the stack

### Arguments
| Param              | Type     | Details                                |
| ------------------ | -------- | -------------------------------------- |
| mode **("model")** | `string` | `"model"`, `"view"`, or `"projection"` |

### Usage
```lua
function framework.draw()
	framework.graphics.push()
		local y = 10 * framework.window.getPixelScale()
		framework.graphics.translate( 0, math.cos( framework.timer.getTime() / 1000 ) * y )

		local width, height = framework.graphics.getSize()
		framework.graphics.polygon( "fill", {
			width / 2,         height / 4,          -- Vertex 1 (X, Y)
			width - width / 4, height - height / 4, -- Vertex 2 (X, Y)
			width / 4,         height - height / 4  -- Vertex 3 (X, Y)
		} )
	framework.graphics.pop()
end
```

### See also
* [`framework.graphics.pop()`](framework.graphics.pop)