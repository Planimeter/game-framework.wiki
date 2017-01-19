## framework.graphics.draw( drawable, x, y, r, sx, sy, ox, oy, kx, ky )
Draws a drawable such as an `image`, `framebuffer` or `model`

### Arguments
| Param    | Type       | Details          |
| -------- | ---------- | ---------------- |
| drawable | `drawable` | drawable to draw |
| x        | `number`   | x translation    |
| y        | `number`   | y translation    |
| r        | `number`   | angle in radians |
| sx       | `number`   | x scaling        |
| sy       | `number`   | y scaling        |
| ox       | `number`   | x offset         |
| oy       | `number`   | y offset         |
| kx       | `number`   | x shearing       |
| ky       | `number`   | y shearing       |

### Usage
```lua
function framework.load()
	whale = framework.graphics.newImage( "whale.png" )
end

function framework.draw()
	framework.graphics.draw( whale, 300, 200 )
end
```
