## framework.graphics.newFramebuffer( width, height )
Creates a framebuffer

If `width` and `height` are not provided, they default to
`framework.graphics.getSize()`.

### Arguments
| Param  | Type     | Details               |
| ------ | -------- | --------------------- |
| width  | `number` | width of framebuffer  |
| height | `number` | height of framebuffer |

### Usage
```lua
function framework.load( arg )
	framebuffer = framework.graphics.newFramebuffer()
	framework.graphics.setFramebuffer( framebuffer )
		local width, height = framework.graphics.getSize()
		framework.graphics.polygon( "fill", {
			width / 2,         height / 4,          -- Vertex 1 (X, Y)
			width - width / 4, height - height / 4, -- Vertex 2 (X, Y)
			width / 4,         height - height / 4  -- Vertex 3 (X, Y)
		} )
	framework.graphics.setFramebuffer()
end

function framework.draw()
	framework.graphics.draw( framebuffer )
end
```

### See also
* [`framework.graphics.getFramebuffer()`](framework.graphics.getFramebuffer)
* [`framework.graphics.setFramebuffer()`](framework.graphics.setFramebuffer)
* [`framework.graphics.draw()`](framework.graphics.draw)
