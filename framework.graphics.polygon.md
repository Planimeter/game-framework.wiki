## framework.graphics.polygon( mode, vertices )

Draws a polygon

### Arguments
| Param        | Type     | Details              |
| ------------ | -------- | -------------------- |
| mode         | `string` | `"line"` or `"fill"` |
| vertices     | `table`  | x and y coordinates  |

### Usage
```lua
local width, height = framework.graphics.getSize()
framework.graphics.polygon( "fill", {
	width / 2,         height / 4,          -- Vertex 1 (X, Y)
	width - width / 4, height - height / 4, -- Vertex 2 (X, Y)
	width / 4,         height - height / 4  -- Vertex 3 (X, Y)
} )
```

### See also
* [`framework.graphics.rectangle()`](framework.graphics.rectangle)