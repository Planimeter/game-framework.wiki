## framework.graphics.print( text, x, y, r, sx, sy, ox, oy, kx, ky )
Draws text

### Arguments
| Param      | Type     | Details          |
| ---------- | -------- | ---------------- |
| text       | `string` | text to draw     |
| x **(0)**  | `number` | x translation    |
| y **(0)**  | `number` | y translation    |
| r **(0)**  | `number` | angle in radians |
| sx **(1)** | `number` | x scaling        |
| sy **(1)** | `number` | y scaling        |
| ox **(0)** | `number` | x offset         |
| oy **(0)** | `number` | y offset         |
| kx **(0)** | `number` | x shearing       |
| ky **(0)** | `number` | y shearing       |

### Usage
```lua
function framework.draw()
	framework.graphics.print( "Hello World!", 400, 300 )
end
```

### See also
* [`framework.graphics.newFont()`](framework.graphics.newFont)
* [`framework.graphics.getFont()`](framework.graphics.getFont)
* [`framework.graphics.setFont()`](framework.graphics.setFont)
