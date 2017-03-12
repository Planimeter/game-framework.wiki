## framework.graphics.newFont( filename, size )
Loads a font

### Arguments
| Param         | Type     | Details      |
| ------------- | -------- | ------------ |
| filename      | `string` | font to load |
| size **(16)** | `number` | px font size |

### Usage
```lua
local font = framework.graphics.newFont( "fonts/Vera.ttf" )
framework.graphics.setFont( font )
```

### See also
* [`framework.graphics.getFont()`](framework.graphics.getFont)
* [`framework.graphics.setFont()`](framework.graphics.setFont)
* [`framework.graphics.print()`](framework.graphics.print)
