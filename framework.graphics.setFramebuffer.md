## framework.graphics.setFramebuffer( framebuffer )
Sets the currently bound framebuffer

### Arguments
| Param       | Type          | Details     |
| ----------- | ------------- | ----------- |
| framebuffer | `framebuffer` |             |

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
* [`framework.graphics.newFramebuffer()`](framework.graphics.newFramebuffer)
* [`framework.graphics.getFramebuffer()`](framework.graphics.getFramebuffer)
* [`framework.graphics.draw()`](framework.graphics.draw)
