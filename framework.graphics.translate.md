## framework.graphics.translate( x, y, z )
Translates the `model` coordinates

### Arguments
| Param     | Type     | Details       |
| --------- | -------- | ------------- |
| x         | `number` | x translation |
| y         | `number` | y translation |
| z **(0)** | `number` | z translation |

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
* [`framework.graphics.origin()`](framework.graphics.origin)
* [`framework.graphics.rotate()`](framework.graphics.rotate)
* [`framework.graphics.scale()`](framework.graphics.scale)
