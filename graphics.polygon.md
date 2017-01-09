## graphics.polygon( mode, vertices )

* `string` `mode`
* `table` `vertices`

### Usage

```lua
	local width, height = framework.graphics.getSize()
	framework.graphics.polygon( "fill", {
		width / 2,         height / 4,          -- Vertex 1 (X, Y)
		width - width / 4, height - height / 4, -- Vertex 2 (X, Y)
		width / 4,         height - height / 4  -- Vertex 3 (X, Y)
	} )
```
 