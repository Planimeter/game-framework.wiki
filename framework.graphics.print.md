## framework.graphics.print( text, x, y, r, sx, sy, ox, oy, kx, ky )
Draws text

### Arguments
| Param | Type     | Details          |
| ----- | -------- | ---------------- |
| text  | `string` | text to draw     |
| x     | `number` | x translation    |
| y     | `number` | y translation    |
| r     | `number` | angle in radians |
| sx    | `number` | x scaling        |
| sy    | `number` | y scaling        |
| ox    | `number` | x offset         |
| oy    | `number` | y offset         |
| kx    | `number` | x shearing       |
| ky    | `number` | y shearing       |

### Usage
```lua
function framework.draw()
	framework.graphics.print( "Hello World!", 400, 300 )
end
```