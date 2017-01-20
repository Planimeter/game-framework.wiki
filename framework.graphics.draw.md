## framework.graphics.draw( drawable, x, y, r, sx, sy, ox, oy, kx, ky )
Draws a drawable such as an `image`, `framebuffer` or `model`

### Arguments
| Param       | Type       | Details          |
| ----------- | ---------- | ---------------- |
| drawable    | `drawable` | drawable to draw |
| x **(0)**   | `number`   | x translation    |
| y **(0)**   | `number`   | y translation    |
| r **(0)**   | `number`   | angle in radians |
| sx **(1)**  | `number`   | x scaling        |
| sy **(sx)** | `number`   | y scaling        |
| ox **(0)**  | `number`   | x offset         |
| oy **(0)**  | `number`   | y offset         |
| kx **(0)**  | `number`   | x shearing       |
| ky **(0)**  | `number`   | y shearing       |

### Usage
```lua
function framework.load()
	whale = framework.graphics.newImage( "whale.png" )
end

function framework.draw()
	framework.graphics.draw( whale, 300, 200 )
end
```